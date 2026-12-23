# Folkdiktning inventory and media migration

This is the edition-specific companion to the [base-app plan](README.md). The inventory reflects the local checkouts and public API on 23 December 2026. Re-run the comparisons against the deployment candidate before switching over.

## What the legacy site uses

Paths in this table are relative to the named checkout. The production overlay uses the `slsfinland/digital_edition_web:1.6` image. Treat the checked-out legacy source as a guide to behavior and check differences against the running edition.

| Checkout and revision | Evidence |
| --- | --- |
| `digital_edition_web` at `b5cfe5db` | `src/app/app.html` and `app.component.ts` build Musik. `src/pages/music/` and `src/pages/content/` read Markdown. `src/components/list-of-songs/`, `src/pages/song/`, `src/app/models/song.model.ts` and `src/app/services/song/song.service.ts` implement the list, detail and downloads. `src/pages/occurrences-result/` and `src/components/simple-search/` also open songs. |
| `folkdiktning_prod_web` at `7df16ccc` | `project_files_web/config-sample.json`, `assets/translations/sv.json` under that directory, and the [deployed configuration](https://folkdiktning.sls.fi/config.json) establish the menus and person types. `Dockerfile` copies all three media directories. `project_files_web/index.html` loads MIDIjs and `nginx.default` overrides the file types. |
| `fsfd_files` at `bd2f3ec0` | `required-files/md/sv/` contains the prose, examples and old links. The `json/`, `sib/`, `musicxml/` and `song-example-images/` directories under `required-files/` provide historical material for reconciliation. The old `docker-web/config-sample.json` uses different person types. |
| `digital-edition-frontend-ng` at `1b3f1de` | The [routing](../../../src/app/app.routes.ts), [menu](../../../src/app/components/menus/main-side/main-side-menu.component.ts), [Markdown](../../../src/app/services/markdown.service.ts) and [named entity](../../../src/app/services/named-entity.service.ts) code are the integration points. |
| `digital_edition_api` at `a3ac7c6b` | The [API plan](API.md) describes the existing songs and occurrence handlers and two proposed additions. Both use the existing database read-only. |
| `folkdiktning-files` at `7a6e7b02` | New backend files repository on `granska`. See [B1](BACKEND.md#b1-prepare-folkdiktning-files) for starter content, destination paths and the required imports. |

Use the following existing settings in the **fork**. Add the [Folkdiktning menu switch](IMPLEMENTATION.md#1-gate-the-routes) when the feature is available. The switch activates the whole Musik section. Keep the ordinary index menu slots off if they would duplicate entries under Musik. The fork needs no custom TypeScript outside its project configuration.

Omit the final slash in `backendBaseURL` because services append `/` and the project name. Use the numeric project ID for project-scoped search filters. Keep the base project's values intact.

| Setting | Folkdiktning value |
| --- | --- |
| `app.siteURLOrigin` | `https://folkdiktning.sls.fi` |
| `app.backendBaseURL` | `{candidate}/digitaledition`. Replace the placeholder with the verified origin from B4. The legacy API at `https://folkdiktning-api.sls.fi/digitaledition` is the comparison baseline. |
| `app.projectNameDB` | `fsfd` |
| `app.projectId` | `4` |
| `app.i18n.languages` | `[{ code: 'sv', label: 'Svenska', region: 'FI' }]` |
| `app.i18n.defaultLanguage` | `sv` |
| `component.topMenu.showLanguageButton` | `false` |
| `app.prebuild.featureBasedRoutes` | `true`. Check the other enabled features against the generated production routes too. |

**Swedish is the only supported language for Folkdiktning.** Follow the [single-language setup](../../PROJECT-CUSTOMIZATION.md#select-or-add-languages) in the fork. Set Angular's build `localize` to `["sv"]`, retain only the Swedish locale, translation target, development configuration and launcher, and set nginx's default locale to `sv`. Verify `/sv/` and unprefixed requests. Do not remove any languages from the shared base app or add a translation workflow for the Folkdiktning-only UI.

## Content and API checks

The links below describe the **legacy API**. Compare its [Swedish menu tree](https://folkdiktning-api.sls.fi/digitaledition/fsfd/static-pages-toc/sv) with the new tree for order and titles. Musikvolymerna currently reads [sv-09](https://folkdiktning-api.sls.fi/digitaledition/fsfd/md/sv-09) and Finlandssvensk spelmanstradition reads [sv-03-03](https://folkdiktning-api.sls.fi/digitaledition/fsfd/md/sv-03-03). The remaining four destinations before Låttyper are indexes. The production person types are `playman` and `recorder`. The older sample values `musician` and `writer` would give the wrong filters.

The [first category](https://folkdiktning-api.sls.fi/digitaledition/fsfd/md/sv-04-01) illustrates two leading Markdown comments. The first provides the API filter. The second names an editorial example by file stem. The body also contains a link to that example, links to named entities, image references and credits.

```md
<!-- {songtype:"avskedsceremonier"} -->
<!--SONGEXAMPLESTART--via3_306a--SONGEXAMPLEEND-->
```

The table pairs the local Swedish Markdown files with live `GET /fsfd/songs/filtered?category=…` responses. In the [new files layout](BACKEND.md#reconcile-swedish-markdown) the landing page moves to `sv-14-01`, the tradition article keeps its ID and each `04-NN` category initially becomes `14-02-NN`. Copy the API filter column once to establish [permanent category route names](IMPLEMENTATION.md#category-links). Keep these names stable through later file, title or filter changes. Row counts are useful for migration comparisons. They must never control pagination or appear as hard-coded UI values.

| Legacy node | Menu title | API filter | Rows | Example stem | Linked song ID |
| --- | --- | --- | ---: | --- | ---: |
| 04-01 | Avskedsceremonier | avskedsceremonier | 27 | via3_306a | 32435 |
| 04-02 | Brudmarscher | brudmarscher | 109 | via3_56d | 32553 |
| 04-03 | Bröllopsdanser | bröllopsdanser | 11 | via3_337 | 32466 |
| 04-04 | Kontradanser, långdanser, fyrkantsdanser, purpuri m.m. | hamburgska | 19 | via2_1482 | 32010 |
| 04-05 | Lyckönskningar | lyckönskningar | 31 | via3_180 | 32310 |
| 04-06 | Masurka | masurka | 177 | via2_1266 | 31793 |
| 04-07 | Menuett | menuett | 245 | via1_227 | 29654 |
| 04-08 | Måltidsmusik | måltidsmusik | 29 | via3_203 | 32333 |
| 04-09 | Polka och shottis | polka | 318 | via2_704 | 31231 |
| 04-10 | Polonäs | polonäs | 38 | via1_1064a | 30490 |
| 04-11 | Polska | polska | 671 | via1_729 | 30490 |
| 04-12 | Skålar | skålar | 61 | via3_223c | 32353 |
| 04-13 | Vals | vals | 618 | via2_14n | 30541 |

### Cases requiring explicit handling

1. **Song 32538.** The category row associates `via3_29` with Axel Backas, Lappträsk and recorder Ragnar Hollmerus. The detail gives J. L. Jansson, Kökar, recorder Otto Andersson and type `skålar`. The catalogue number and lyrics printed on the score in the supplied screenshot agree with the detail. In the historical `fsfd_files/required-files/json/` files, `via3_29.json` and `via3_290c.json` differ only in `id`. Both describe Backas's *Ungmorsbyte*, no. 290c, SLS 360, p. 163. The list and detail already agree for no. 290c, song 32419. Ask the editors to confirm the intended category and entity links for 32538 against the printed edition and archival references. Keep its song ID stable and use verified entity links. [Avskedsceremonier list](https://folkdiktning-api.sls.fi/digitaledition/fsfd/songs/filtered?category=avskedsceremonier), [32538 detail](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/32538), [32419 detail](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/32419).
2. **Example outside the list.** Bröllopsdanser's marker `via3_337`, its link to 32466 and the prose about Erik Isaksson in Hitis agree. The detail calls the type `Polska / bröllopsdanser` and says it was danced after the bride's toast. The legacy list indexes it under the single tag `polska`. Preserve the example and ask whether it should also appear in the Bröllopsdanser list. Treat the old link suffix `all` as standalone navigation during migration. [Bröllopsdanser Markdown](https://folkdiktning-api.sls.fi/digitaledition/fsfd/md/sv-04-03), [32466 detail](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/32466), [Polska list](https://folkdiktning-api.sls.fi/digitaledition/fsfd/songs/filtered?category=polska).
3. **Polska links to the Polonäs example.** The Polska marker and prose refer to `VIA1_729`, Anders Kengo of Jeppo. Record 30156 also agrees on recorder Otto Andersson and year 1905. The link opens 30490, `VIA1_1064a`, Hans Jakob Hansson's polonäs. Confirm the intended example, then correct the link in the Polska source. Preserve existing links from Polonäs to 30490. [Polska Markdown](https://folkdiktning-api.sls.fi/digitaledition/fsfd/md/sv-04-11), [30156 detail](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/30156), [30490 detail](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/30490).
4. **Coverage.** The unfiltered response has 2,816 rows and gives IDs for 2,811 distinct songs. A read-only database check found 3,125 public Folkdiktning records. Of the 314 outside the list by ID, 46 had no linked song event and 268 had a song event that failed a legacy join. The [five null rows](#five-legacy-rows-without-song-ids) account for five of the 46. A lookup found no matching event keys for the [remaining 41 songs](#songs-without-a-linked-event). The [268 linked songs](#songs-with-a-linked-event-missing-from-the-legacy-list) have been grouped by the legacy joins they fail. The 13 menu pages expose 13 of the 23 observed tags. Ask whether broad headings should cover more tags, for example `schottisch` under Polka och shottis. Keep the existing filters pending editorial review. The unfiltered legacy result requires omitting the category parameter. [Unfiltered response](https://folkdiktning-api.sls.fi/digitaledition/fsfd/songs/filtered), [response for `category=all`](https://folkdiktning-api.sls.fi/digitaledition/fsfd/songs/filtered?category=all).
5. **Occurrence identifiers.** For Matts Hållfast (subject 11224), the general response uses `7208` for the event and `55993` for its occurrence. The project-specific row also gives `song_id` and `publication_song_id`, both `32435`. Use the latter ID for the song link. The Esbo sample has 94 rows for 47 song IDs and the Avskedsceremonier tag sample has 68 rows for 34 IDs. Deduplicate by song ID for navigation and confirm publication eligibility on the backend, since the scoped rows lack `publication_published`. [General subject response](https://folkdiktning-api.sls.fi/digitaledition/occurrences/subject/11224), [project-specific subject response](https://folkdiktning-api.sls.fi/digitaledition/fsfd/subject/occurrences/11224/), [Esbo](https://folkdiktning-api.sls.fi/digitaledition/fsfd/location/occurrences/8176/), [Avskedsceremonier tag](https://folkdiktning-api.sls.fi/digitaledition/fsfd/tag/occurrences/3251/).

### Five legacy rows without song IDs

The historical JSON records under `fsfd_files/required-files/json/` explicitly pair each stem with a printed number. The corresponding public song records agree with the legacy list on performer, recorder, place and type. Each occurrence also has a matching publication and catalogue key in the public subject response. All five stems have a MIDI, MusicXML and score JPEG in `folkdiktning_prod_web`.

| Legacy stem | Catalogue key | Song ID | Event ID | Occurrence ID | Publication ID |
| --- | --- | ---: | ---: | ---: | ---: |
| `via1_28` | `VIA1_28a` | [29455](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/29455) | 4571 | 53356 | 2201 |
| `via1_246` | `VIA1_246a` | [29673](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/29673) | 4533 | 53318 | 2201 |
| `via2_1196a` | `VIA2_1196a*` | [31723](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/31723) | 5572 | 54357 | 2202 |
| `via2_419` | `VIA2_419a` | [30946](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/30946) | 6344 | 55129 | 2202 |
| `via2_420` | `VIA2_420b` | [30947](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/30947) | 6346 | 55131 | 2202 |

Use the table as the correction checklist for the edition's maintainers before B1. Verify the occurrence, event and publication IDs, then set each occurrence's `publication_song_id` to the verified song ID in the source database. Keep catalogue suffixes that identify individual melodies. For instance, VIA1 29b has its own record, [29456](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/29456).

Align the three source media filenames for each song with its corrected catalogue key. The four letter-suffix cases can use the stems `via1_28a`, `via1_246a`, `via2_419a` and `via2_420b`. The database audit found that song 31723 is the only `publication_song` record with an asterisk in `original_id`. Use `VIA2_1196a` as its filename-safe key after verifying uniqueness, preserve the printed asterisk with the edition's annotation, and use the existing `via2_1196a` media files. Verify that the source list and entity responses now return all five numeric IDs and that the three files for each song resolve from the corrected catalogue key. Keep the table as a record of the old stems and the verified identities.

### Songs with a linked event missing from the legacy list

The database audit found a tag and a location on a linked event for each of these 268 songs. The legacy list requires a performer connection carrying both a tag and a location, plus a recorder connection on the same event. The new category lists should use the verified tag association independently of those personal and place links.

| Legacy join failure | Songs | Catalogue evidence |
| --- | ---: | --- |
| No performer connection | 243 | Blank performer, including VIA1 3b. The recorder and Menuett keyword indexes already link to song 29430. [Recorder occurrences](https://folkdiktning-api.sls.fi/digitaledition/fsfd/subject/occurrences/11547/), [Menuett occurrences](https://folkdiktning-api.sls.fi/digitaledition/fsfd/tag/occurrences/3239/). |
| No performer or recorder connection | 22 | Blank performer and recorder. Keep unknown roles blank and use each verified association when building its corresponding list. |
| No recorder connection | 2 | The notes explicitly describe the recorder as unknown for [VIA3 86a](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/32216) and [VIA3 3a](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/32512). |
| No performer connection | 1 | The printed volume confirms Gästgivare Häggman as the singer for VIA3 27. The recorder connection also needs correction. [Song 32536](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/32536). |

**VIA3 27 has an incorrect recorder connection.** Its score and catalogue lyrics agree, and the printed volume confirms Häggman as performer. The catalogue gives Purmo and Otto Andersson, while the recorder index links event 7170, connection 52913, to Bertel Malm. The archived `via3_27.json` duplicates `via3_270l.json` apart from the ID and describes VIA3 270l in Houtskär, recorded by Malm. VIA3 270l is a separate song, 32399, with event 7171. Correct connection 52913 to the verified recorder for VIA3 27 before migration and check the place connection against the source. Keep Häggman's printed attribution and add a person link only if a matching person record can be verified. [VIA3 27 detail](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/32536), [Bertel Malm's occurrences](https://folkdiktning-api.sls.fi/digitaledition/fsfd/subject/occurrences/11586/), [VIA3 270l detail](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/32399).

### Songs without a linked event

The database lookup found no matching event key for any of the 41 songs after checking exact catalogue keys, trailing asterisks and alternate suffixes for the same volume and melody number. Check their catalogue types and attributions against the edition sources. Where a song should appear under a category, person, place or keyword, verify that association and record it in the source database before migration. An existing event with a nonstandard description requires separate evidence before it can be linked.

The [41-song audit](UNLINKED-SONGS.md) records the historical and production media evidence for every row. It identifies 18 complete sets under the catalogue stem, including 12 with a missing printed page reference. A follow-up lookup found no event for any of the three literal Swedish spellings corresponding to the ASCII catalogue keys.

The published song record supplies the detail page and unfiltered catalogue entry. Membership in a filtered list depends on the corresponding verified association. Record any cases where the editors confirm that a direct catalogue entry is sufficient.

## Files and ownership

Import originals from `folkdiktning_prod_web/project_files_web/assets/` into [folkdiktning-files](BACKEND.md#import-the-song-files). Once verified, use the new repository as the maintained source for subsequent releases. The three media directories occupy about 414 MiB. Each contains files for all 13 example stems and for `via3_29` (song 32538). File counts alone cannot establish the number of published songs.

| Format | Production directory | Files | Older material in `fsfd_files` |
| --- | --- | ---: | --- |
| MIDI | `midi-files/` | 3,130 | `docker-web/assets/midi-files/` has 1,088 MIDI files, all VIA1. |
| MusicXML | `musicxml/` | 3,119 | `required-files/musicxml/` has 2,742 XML files, VIA1 and VIA2. |
| Score JPEG | `jpeg-files/` | 3,236 | `required-files/song-example-images/` has 643 page images named by directory and page number. They serve a separate collection-reader use case. |

The production directories contain 3,253 distinct case-folded stems, of which 3,113 have all three formats. Comparing lowercased list `song_name` values with exact production filenames found JPEGs for every returned name. Seven lacked both matching MIDI and XML files — `via1_356a`, `via1_808`, `via3_177j`, `via3_265g`, `via3_294g`, `via3_39` and `via3_92`. This is a filename check. Verify the detail key and contents before declaring a file missing or publishing it.

### Transition and target service

1. **Inventory the source files in B1.** Record exact filenames, byte counts, checksums and image dimensions. Report case and Unicode differences, duplicate keys, empty or invalid files and possible extra pages such as `via2_100_1.jpg`. Review the older files for gaps with an editor. Retain the originals, Sibelius sources and audit history. Never overwrite one version on the strength of a matching name.
2. **Prepare and publish the release in B2 and B3.** Prepare the tooling and audio samples in B2. In B3, join the inventory to published IDs and original keys from the candidate's read-only list endpoint. Report ambiguous IDs and orphans. Publish approved files from the pinned `folkdiktning-files` revision to versioned, backed-up static storage. A read-only nginx mount is sufficient. Keep the bytes out of Angular's `public/` tree, the SSR process and the base repository. The fork can still supply small editorial illustrations in `public/assets/images/` for the Markdown paths. Check every image credit and relative URL.
3. **Publish availability.** Generate a JSON inventory keyed by numeric song ID outside the database. Mount it read-only for `digital_edition_api`. The new [detail endpoint](API.md#proposed-contract) returns the matching entry as `media` in the same response. The legacy singular `/fsfd/song/32538` stays unchanged. Serve approved public media under `/digitaledition/fsfd/song-media/` through a dedicated nginx location before the general API handler.

   ```json
   {
     "songId": 32538,
     "originalId": "VIA3_29",
     "scores": [{ "src": "song-media/v1/jpeg-files/via3_29.jpg", "download": "song-media/v1/download/via3_29.jpg" }],
     "midi": "song-media/v1/download/via3_29.mid",
     "musicXml": "song-media/v1/download/via3_29.xml",
     "audio": "song-media/v1/audio/via3_29.mp3"
   }
   ```

   The example shows a possible release after audio rendering. Omit unavailable formats, use an empty score array if necessary and add measured width and height to each image. Resolve paths against the new project base `{candidate}/digitaledition/fsfd/` and require that the result stays within its `song-media/` prefix. Match the response ID and original key to the detail record. Never build paths from a title, arbitrary URL input or an unchecked filename. Avoid per-file probes on page load.
4. **Separate viewing from saving.** Serve inline JPEGs as `image/jpeg`, rendered audio as `audio/mpeg` with byte ranges, and original files with suitable MIDI, MusicXML and JPEG types and `Content-Disposition: attachment` plus the original filename on download URLs. The current [JPEG](https://folkdiktning.sls.fi/assets/jpeg-files/via3_29.jpg), [MIDI](https://folkdiktning.sls.fi/assets/midi-files/via3_29.mid) and [XML](https://folkdiktning.sls.fi/assets/musicxml/via3_29.xml) returned HTTP 200 with `application/octet-stream` on HEAD. Check actual bytes as well. Test cross-origin requests from staging and production, allow the required origins for JSON access and verify the site media policy. Cache versioned bytes long-term and revalidate mutable metadata.
5. **Switch without losing old files.** Publish the complete media release first, compare checksums and test the sample links. Point staging at it. Before replacing the old web container, explicitly route `/assets/midi-files/`, `/assets/musicxml/` and `/assets/jpeg-files/` to the independent copy at the public host, ahead of the frontend's static file handling. Preserve case, paths and filenames. Verify real 404s for absent files. Keep the old image, media version and API contract available through the rollback window. Repoint the fork and aliases together if a release fails.

For ongoing updates, the edition backend owns metadata, permitted formats and associations. Publish media and its inventory atomically as part of an edition data release. No Angular rebuild should be necessary to add or correct a score.
