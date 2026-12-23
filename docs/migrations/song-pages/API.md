# Read-only song API for Folkdiktning

Implement and test these additions in `digital_edition_api` during [B2](BACKEND.md#b2-add-the-song-api-and-prepare-media). Deploy the tested revision with `folkdiktning-files` mounted as its file root in [B3](BACKEND.md#b3-start-the-separate-api-and-publish-media). Read the [corrected catalogue](BACKEND.md#before-implementation-correct-the-source-data) through a read-only database connection and use a generated inventory of the corrected media files.

## Why add endpoints

The local API checkout at `a3ac7c6b` registers the `songs` blueprint under `/digitaledition` in `sls_api/__init__.py`. Check the deployed revision before implementing. Three existing behaviors matter for the [observed data discrepancies](FOLKDIKTNING.md#cases-requiring-explicit-handling).

| Existing handler | Implication |
| --- | --- |
| `get_publication_song` in `sls_api/endpoints/songs.py` | `/fsfd/song/<string:song_id>` reads `publication_song` by numeric ID or original key. The separate `/fsfd/song/id/<int:song_id>/` reads a different table, `song`. Use `publication_song.id` for the new pages. |
| `get_songs_filtered` in the same file | `/fsfd/songs/filtered` calls the event description `song_name` and uses event connections for people, places and tags. Its joins require both a performer and a recorder. A list can omit songs and disagree with detail metadata. |
| `sls_api/endpoints/occurrences.py` | The general and project-specific endpoints expose different identifiers and publication information. The song UI needs a consistent list by entity ID. |

Keep existing routes, parameter precedence, response shapes, status codes and file download behavior intact. Changing the meaning of `song_name` or deduplicating the existing list in place could break clients. Add two GET handlers to the existing songs blueprint. Keep their queries and mapping together. Leave search and general occurrence endpoints unchanged. The candidate uses the [existing Markdown endpoints](BACKEND.md#keep-music-in-the-shared-markdown-tree) with a different tree. Use the [ID mapping](BACKEND.md#reconcile-swedish-markdown) for content comparisons and preserve the original host for clients using the old IDs.

## Source of each field

| Data | Legacy source | New endpoints |
| --- | --- | --- |
| Title, reference, descriptive type, performer and recorder names, and place shown to the reader | Detail reads `publication_song`. The filtered list derives its display data from event descriptions and joins to tag, subject and location records. | Read these fields from `publication_song` for both views. Select a smaller projection for list rows. |
| Membership in a category or entity index | The category Markdown selects a tag. `event_occurrence` and `event_connection` supply event associations. The legacy list requires a performer, a recorder and a location to return the row. | Use verified event associations for membership and entity IDs. Apply the requested association independently so a missing performer can coexist with a valid category tag. |
| Editorial prose and examples | Markdown files and their leading comments. | Keep these in the edition Markdown. |
| Files available for the song | Legacy detail looks for frontend assets named from `song_original_id`. | Resolve availability from the generated inventory of the corrected files. |

Use the [VIA3 29 discrepancy](FOLKDIKTNING.md#cases-requiring-explicit-handling) as a regression case for agreement between catalogue fields and entity links. The historical JSON is evidence for correcting the source data. The live song handlers read the database.

## Proposed contract

Examples are relative to `{candidate}/digitaledition`, the new API base recorded in B3. Use Flask's project path parameter and the edition configuration. Enable the new reads for the configured Folkdiktning project. All content is Swedish. There is no language parameter.

| Request | Purpose |
| --- | --- |
| `GET /fsfd/songs/32538` | One published song with full detail, verified entity links and available media. Use an integer path converter so `/songs/filtered` keeps its existing meaning. |
| `GET /fsfd/songs?category=avskedsceremonier&limit=50&offset=0` | One page of songs associated with the category tag from the Markdown marker. Preserve this membership independently of the song's descriptive type. |
| `GET /fsfd/songs?subject_id=11224` | The person's songs, for both the entity dialog and return list. Accept the existing numeric subject ID for either role. |
| `GET /fsfd/songs?location_id=8176` or `GET /fsfd/songs?tag_id=3251` | The same summary format filtered by place or keyword ID. |
| `GET /fsfd/songs?limit=100&offset=0` | One page of the unfiltered published catalogue for release checks, inventory and sitemap generation. Collect subsequent pages outside public page rendering. |

**List.** Return a JSON object with `items` and `next_offset`, one item per distinct visible `song_id`. Use `next_offset: null` for the last page or an empty result. Start with a default limit of 50 and a maximum of 100, subject to staging measurements. Fetch one extra row to establish whether another page exists. Each item carries `song_original_id`, `song_volume`, `song_number`, `song_variant`, `song_name`, `song_type`, performer and recorder display data, `song_place`, `song_landscape` and verified `links`. Use the same `song_*` names and values as the detail projection. Omit lyrics, comments and media from lists. Accept at most one filter alongside pagination. Reject malformed, blank, repeated or conflicting filters and invalid page parameters with 400.

**Detail.** Return the existing `publication_song` detail fields, plus `links` and the [media object](FOLKDIKTNING.md#transition-and-target-service). Give `links` separate arrays for performers, recorders, places and tags. Each link has an entity ID and display label. Return empty arrays for unverified links. A known missing format is omitted. If the inventory is unavailable, return the text with `media: null` and log the operational error. Return 404 for absent, out-of-project or non-visible songs. Keep backend failures distinct from empty results.

## Query and media rules

1. Reuse `@reader_auth_required()`, `get_project_config` and the visibility rules from `sls_api/endpoints/generics.py`. Join `publication_song.publication_id` to `publication`, then `publication_collection` and `project`. Resolve the project from the request and verify that `fsfd` resolves to 4 in staging. Apply the existing deletion checks and publication thresholds for the whole chain. Use `resolve_project_published_threshold` and `can_show_published_values` or the equivalent set-based predicates. Apply the same rules to list, detail, inventory export and sitemap.
2. Select display metadata from `publication_song` in both queries. For a filter, require a matching song event via `event_occurrence.publication_song_id`, the corresponding publication, `event` and `event_connection`. Use the corrected database associations for the [five occurrences](FOLKDIKTNING.md#five-legacy-rows-without-song-ids). Match the requested tag name or entity ID with bound parameters and evaluate each association independently. A verified tag qualifies a song for its category even when performer, recorder or place links are absent. Filter out deleted relations and unrelated projects. Use an existence test for membership and a batched lookup for linked entities. Keep songs with missing roles in the unfiltered catalogue.
3. Distinguish an event association from an identity match. Verify that list and detail agree for 32538 against the catalogue and entity links approved by the editors. Report any mismatch as a source data error for the maintainers to correct.
4. Generate the inventory once per media release from approved files and the read-only list of song IDs and keys. Check that the corrected catalogue keys match the source filenames. Mount the inventory read-only for the API, keyed by song ID and checked against `song_original_id`. Return versioned paths relative to the project API base, such as `song-media/v1/jpeg-files/via3_29.jpg`. Serve those public bytes from the edition's nginx or storage service. Only approved public files go into this mount. No directory scans, per-file network probes or audio conversion during a request.
5. Apply a deterministic natural catalogue order before paging, with `song_id` as the final tie-breaker. Resolve membership, visibility and deduplication before taking the page. Fetch summary entity links for that page in batches. Measure the largest category and entity lists with the existing schema, including the first and later pages. Verify the [SSR request boundaries](IMPLEMENTATION.md#server-rendering-and-discovery) independently of the query timings.
6. If the bounded browser requests still perform poorly on staging, generate published list pages from the same projection during a backend data release. Serve the generated results through the list endpoint or as static JSON. Tie their refresh to catalogue and association changes, including withdrawals, so detail, lists and sitemap agree. Keep the public-only export separate from any protected catalogue. Account for the time a generated list can lag a corrected detail record when evaluating this option.

## Delivery and tests

- **B1 and B2** — Freeze small examples of the old responses and agree on expected differences. Include 32538, 32435, 32466, 30156, subject 11224, repeats, a hidden publication, another project and partial media. Cover [29430 and 32216](FOLKDIKTNING.md#songs-with-a-linked-event-missing-from-the-legacy-list) as valid category members with a missing performer or recorder. Use synthetic fixtures for non-public cases. Implement the two routes and test them before deployment.
- **B3 and B4** — Deploy the tested revision to the candidate and verify it through a read-only database connection. Compare all 13 category ID sets, entity results and the full catalogue with the old responses. Explain changes due to visibility, missing roles, duplicate joins or disputed associations. Supply verified fixtures for subsequent Angular tests.
- **Regression tests** — Follow `tests/test_route_types.py` for isolated blueprint tests. Cover the new integer route, old string identifiers, `/songs/filtered`, `/song-files/…`, current occurrence payloads, reader authentication, invalid filters, project isolation, publication status, duplicate relations, missing files and backend errors. Run `python -m unittest discover -s tests -v` and `flake8 sls_api tests --count --extend-ignore=E501 --show-source --statistics` in the API environment.
- **Release** — Keep the original API and frontend paired throughout staging. Verify compatibility using the existing endpoint tests. Enable the new fork against the separate API only after [B4](BACKEND.md#b4-verify-the-backend-before-frontend-work). If the new site fails, restore the previous frontend with its original API and assets. No database rollback is needed.
