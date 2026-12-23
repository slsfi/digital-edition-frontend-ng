# First steps for the Folkdiktning backend

Complete the [source data corrections](#before-implementation-correct-the-source-data) first. Then prepare `folkdiktning-files`, implement the read-only song endpoints and verify them in a **separate instance of `digital_edition_api`** before starting [frontend implementation](IMPLEMENTATION.md).

## Before implementation, correct the source data

The edition's maintainers correct confirmed data errors in the authoritative database, filenames or Markdown before B1. Use the [discrepancy inventory](FOLKDIKTNING.md#cases-requiring-explicit-handling) to track the work, including the [five missing song links](FOLKDIKTNING.md#five-legacy-rows-without-song-ids) and the remaining coverage investigation. Record the verified database state and source revisions for B1. The migration uses that baseline through a read-only connection.

## B1. Prepare folkdiktning-files

### Establish the baseline

At `7a6e7b02` on `granska`, the new repository has the modern directory structure. It already contains XML sources in `documents/`. Its `html/`, `xml/`, `toc/` and `xslt/` directories contain placeholders. The Swedish start page describes Edvard Westermarck, the About page is a stub and an English starter tree is present. No song media directories are present.

Work in a review branch from the agreed files revision. Keep a record of source revisions and checksums. Copy the necessary files into the new repository and leave both legacy sources intact for comparison and rollback. Make the Markdown cleanup and the large media import separate changes. Document the layout and update procedure in Swedish in the files repository's README.

### Reconcile Swedish Markdown

Compare `fsfd_files/required-files/md/sv/` with the current public Markdown responses and the [category inventory](FOLKDIKTNING.md#content-and-api-checks). Resolve differences with the editors before replacing newer prose. The existing API matches numbered filename prefixes and reads the first match. Keep exactly one path per numeric ID, including parent folders.

| Source or existing file | Destination under `folkdiktning-files/md/sv/` | Action |
| --- | --- | --- |
| Legacy `01 - Startsida.md` | `01 - Startsidan.md` | Replace the unrelated starter text with the approved Folkdiktning introduction. |
| Legacy `03 - Om/` | Existing `03 - Om utgåvan/` | Merge the six pages by numeric ID. Replace the `01` stub. Preserve `03-03` for the tradition article and `03-05` for citation guidance. |
| Legacy `09 - Musik.md` | `14 - Musik/01 - Musikvolymerna.md` | New landing ID `sv-14-01`. Preserve the legacy bookmark mapping. |
| Legacy `04 - Låttyper/` | `14 - Musik/02 - Låttyper/` | Keep all 13 numbered files, leading comments, examples, credit lines and ordering. The new IDs are `sv-14-02-01` through `sv-14-02-13`. |
| Existing `06`, `404` and `12/` | Same paths | Review the footer logo, home link, search and download instructions against the actual edition. The old footer and contents files are empty. Do not copy them over useful content. |
| Existing `md/en/` | Outside the published Markdown tree | Remove the unused template after checking for original work. Serve only Swedish. |

Check all 13 song links and 24 subject links in the category sources. Keep a mapping of old targets to the [new frontend URLs](IMPLEMENTATION.md#compatibility). The 18 category illustrations and two About illustrations referenced under `assets/images/` are present in `folkdiktning_prod_web/project_files_web/assets/images/`. Record their exact relative paths for the fork's `public/assets/images/` and retain credits. Do not confuse these editorial images with downloadable scores.

### Keep music in the shared Markdown tree

Use `md/sv/14 - Musik/`. The modern [article menu](../../../src/app/components/menus/main-side/main-side-menu.component.ts) reads `04`, [collection titles](../../../src/app/pages/collection/title/collection-title.page.ts) read `09-…` and [legends](../../../src/app/components/collection-text-types/legend/legend.component.ts) use `13`. The chosen paths avoid these allocations and fit the existing Markdown lookup. Keep the old API serving its original IDs.

The existing `/fsfd/static-pages-toc/sv` supplies ordered titles and file IDs. `/fsfd/md/{fileid}` supplies the text. A separate music directory and text endpoint would give editors a second filing convention and maintainers another way to discover, order and load pages. For one Swedish edition with 13 categories, reuse both handlers. Reserve the [new API endpoints](API.md#proposed-contract) for song data.

**Keep file numbers out of new music links.** Record a permanent route name for each category in the migration map alongside its old node, old filter and current Markdown ID. For example, `sv-04-01` and the old filter `avskedsceremonier` lead to `/music/category/avskedsceremonier`. The current file is `sv-14-02-01`. A renumbering changes the lookup, while a reader's bookmark stays valid. Use the [same map throughout the frontend](IMPLEMENTATION.md#category-links).

Review this choice if editors need to add or renumber categories independently of frontend releases. A small read-only category index could then supply stable names, current file IDs, filters and examples from the same files. The Markdown can stay where it is. A general change to numbered Markdown across editions would be a separate migration.

### Import the song files

Use the [production inventory](FOLKDIKTNING.md#files-and-ownership) to check the initial copy. Import from the corrected source revision and preserve its filenames and bytes, including case and Unicode. Use these proposed paths relative to the repository root.

| Source under `folkdiktning_prod_web/project_files_web/assets/` | Target | Baseline |
| --- | --- | ---: |
| `midi-files/` | `midi-files/` | 3,130 MIDI files |
| `musicxml/` | `musicxml/` | 3,119 XML files |
| `jpeg-files/` | `jpeg-files/` | 3,236 score images |

The first two directories match the existing API's `get_song_file` lookup under `file_root`. Keeping MusicXML separate from published edition XML protects it from the XML publisher. Check file size, signature, parseability and checksum after a fresh Linux checkout. Preserve exact XML bytes during checkout. Use the repository's agreed binary storage policy and verify actual file contents if Git LFS is used.

Create a reproducible file inventory from the checked-out sources. Start with stems, exact paths, sizes, checksums and image dimensions. Prepare the release tooling in B2 and bind the inventory to published IDs in B3. Keep the original sources in `folkdiktning-files`. Produce the approved public file tree, downloadable aliases, audio renditions and final manifest as versioned release outputs. Never expose the working checkout as a web root. Record anomalous names, extra pages and gaps for review. Avoid bulk imports of legacy JSON, caches, Sibelius files or page-numbered images as substitutes for song records.

**B1 passes** when the files change is reviewable, every music Markdown ID resolves once, the 13 examples and `via3_29` have their three original formats, and every count or checksum difference has a recorded explanation.

### Track the remaining edition files separately

The new API eventually needs to support the rest of the edition. Record these findings during B1 and verify every enabled reader journey before the site switch. None of these files supplies the standalone song catalogue.

- **Collections.** Validate collection IDs and publication references against the existing API. Legacy `toc/46.json` has no children, `46-old.json` has four top-level entries, `42.json` declares collection 2 and `43.json` is empty. Select or reconstruct valid TOCs from verified sources. Do not treat `songtypes.json` as the Markdown menu. Modern covers use `08-…` and policy pages use `05-…`, so review old `05 - Coverpages/` individually.
- **Reader files.** Preserve `documents/`. Check source names against existing publication references before renaming anything. Keep generated `xml/` and `html/` under the publisher's control. Supply matching XSLT and verified published outputs if those views are required. No publisher job that writes to the database belongs in this migration.
- **Downloads and facsimiles.** All 25 PDFs under `fsfd_files/required-files/downloads/` are Git LFS pointers in the inspected checkout. Retrieve the actual objects from an authoritative source and verify PDF signatures and sizes before importing the required `downloads/<collection>/` files. Check the API's configured facsimile directory or the existing `folder_path` and preserve collection/zoom/page paths with mounts. Inventory legacy `txt/` and `song-example-images/` only for confirmed reader or search dependencies.

## B2. Add the song API and prepare media

Implement and test the [API plan](API.md) in `digital_edition_api`. Use a read-only database connection for integration checks. Test the B1 inventory and manifest handling with one complete record and one partial record. Prepare the release tooling to join the inventory to the published catalogue by verified ID and original key when the separate API starts in B3.

Render sample MIDI files into browser-playable MP3 files with a reproducible synthesizer and an approved sound bank. Record tool, bank and input versions. Compare timing, repeats, pickup notes, tempo and endings against the original MIDI and legacy player on examples from each volume. Obtain editorial approval before rendering the complete set. Regenerate only changed renditions, report failures and preserve original MIDI downloads.

Prepare the [media location and download behavior](FOLKDIKTNING.md#transition-and-target-service) for the separate nginx site. Place it ahead of the general uWSGI location. Mount the manifest read-only for Flask and only the published bytes for nginx during deployment.

**B2 passes** when the endpoint and compatibility tests pass and complete and partial media records can be prepared for deployment.

## B3. Start the separate API and publish media

1. Deploy the B2 revision as a separate `digital_edition_api` instance with its own Compose project, host port, nginx site, service configuration and cache volume. Pin the API and files revisions independently. Record the assigned candidate origin. Use `{candidate}/digitaledition` below as a placeholder. The existing `https://folkdiktning-api.sls.fi/digitaledition` remains the comparison service. Leave its traffic and configuration alone.
2. Provide an environment-specific `sls_api/configs/digital_editions.yml` based on the example. Set the project key to `fsfd`, its `file_root` to the read-only container mount of `folkdiktning-files` (for example `/var/www/folkdiktning-files`), `frontend_languages: ["sv"]` and both `show_unpublished` and `show_internally_published` to false for public parity. Use a path without numeric directory prefixes because `slugify_id` scans the full path.
3. Use a read-only connection to the existing edition database and verify that `fsfd` resolves to project 4. Supply the existing search service configuration for the index checks. Keep credentials and real deployment configuration outside Git. For the public reader instance, omit `security.yml` and the editing tools. The API's security startup can create user tables and a test user. Leave publishing, repository sync and database initialization jobs disabled.
4. Verify startup, database reflection, the existing `/fsfd/song/32538` and the new files via `/fsfd/static-pages-toc/sv` and `/fsfd/md/sv-14-01`. Confirm that the new tree is coming from the new mount before checking the B2 song handlers.
5. Join the B1 inventory to the candidate's published catalogue. Stage a complete record and a partial record, then reconcile and publish the approved media release with its manifest. Record which API image, source files revision and media release belong together.

**B3 passes** when both API instances are reachable independently and the candidate serves the new Swedish tree, song responses and published media.

## B4. Verify the backend before frontend work

Run the following checks on the candidate independently of Angular. Save representative responses as small fixtures, plus a comparison report and the tested release identifiers.

| Check under `{candidate}/digitaledition/fsfd` | Acceptance criterion |
| --- | --- |
| `/static-pages-toc/sv`, `/md/sv-01`, `/md/sv-03-03`, `/md/sv-14-01` and all 13 category IDs | Correct Swedish content, menu order, intact markers, unique IDs and no unrelated template text. Match each route name to exactly one category file and check its filter against the reviewed map. Flag missing, duplicate or unmapped entries before release. |
| Pages of `/songs`, all 13 category queries and `/songs/32538` | Visible IDs only, consistent display fields, explained differences from the legacy API and a reviewed outcome for ambiguous records. Confirm stable ordering, bounded payloads and page completeness. Measure the first and later pages of the largest category and entity lists and record whether a generated list is needed. |
| `/songs?subject_id=11224`, `/songs?location_id=8176`, `/songs?tag_id=3251` | Verified song IDs, no duplicated links, subject 11224 includes 32435. Check person roles and place/keyword search against the candidate's configured search service. |
| [Five songs with corrected source links](FOLKDIKTNING.md#five-legacy-rows-without-song-ids) | Each corrected database occurrence points to its verified song ID. Each song appears once under its verified tag, performer and recorder, and its detail links to all three files from the corrected source. |
| Media paths returned for 32538, the examples and partial records | Correct bytes and content types, attachment names, inline score, audio seek/range support, missing formats and genuine 404s. Test access from the intended browser and SSR environments. |
| Legacy API contracts, invalid requests and rollback | Regression tests pass. The original host still serves its old tree, song pages and downloads. Rolling the candidate back requires no change to the live API or database. |

**Handoff** — Provide the verified API base URL, response fixtures, media release ID, old-to-new Markdown map and an exception list. Resolve contract failures before beginning the [Angular routes](IMPLEMENTATION.md#1-gate-the-routes). Carry approved editorial exceptions and outstanding reader checks into the release checklist.
