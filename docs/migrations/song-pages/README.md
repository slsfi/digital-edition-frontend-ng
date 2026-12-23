# Folkdiktning song pages and music navigation

**Status** — Planned. [Start with the backend files and separate API](BACKEND.md). No files have been migrated, services deployed or application changes made under this plan.

[Finlands svenska folkdiktning](https://folkdiktning.sls.fi/) is the only edition that will use this feature. It is permanently Swedish-only. A reader should be able to open **Musik → Låttyper → Avskedsceremonier**, read the illustrated introduction, choose a melody, inspect the score, listen, download the source files and return to the same place in the list. A saved [link to song 32538](https://folkdiktning.sls.fi/#/song/32538/avskedsceremonier) must still work after the switch.

## Delivery order

**Correct the source data before implementation begins.** The edition's maintainers complete the [source corrections](BACKEND.md#before-implementation-correct-the-source-data) before B1. Run the new backend against the corrected data using a read-only connection, alongside the existing site. Verify the new backend before starting Angular work.

| Backend phase | Deliverable | Ready when |
| --- | --- | --- |
| [B1. Prepare folkdiktning-files](BACKEND.md#b1-prepare-folkdiktning-files) | Reconciled Swedish Markdown, original media, source inventory and a list of any remaining reader dependencies | The new files repository has the right content and verified bytes. Both legacy sources remain intact. |
| [B2. Add the song API and prepare media](BACKEND.md#b2-add-the-song-api-and-prepare-media) | [Two compatible GET endpoints](API.md), media inventory and release tooling | Endpoint and compatibility tests pass and sample media records are ready. |
| [B3. Start the separate API and publish media](BACKEND.md#b3-start-the-separate-api-and-publish-media) | Independent `digital_edition_api` deployment using the new files and the existing database read-only, with published scores, downloads and audio | The candidate serves the Swedish tree, song data and media. Both API instances are independently reachable. |
| [B4. Verify the backend](BACKEND.md#b4-verify-the-backend-before-frontend-work) | Comparison report, sample responses, verified URL and release identifiers | All category, detail, entity and media checks pass or have documented editorial exceptions. |

Use the B4 responses as the reference for the [frontend implementation](IMPLEMENTATION.md). Keep the feature off in the base configuration. Point the Swedish staging fork at the verified candidate API.

| Frontend phase | Deliverable | Ready when |
| --- | --- | --- |
| [1. Gate the routes](IMPLEMENTATION.md#1-gate-the-routes) | Configuration, route generation, runtime matching and test matrix | An enabled staging build recognizes the routes. A filtered disabled build omits them. |
| [2. Build the first song page](IMPLEMENTATION.md#2-build-the-first-song-page) | Direct link, typed detail request, responsive score, metadata and downloads | Song 32538 works on a cold SSR request and on mobile. Absent media leaves the record usable. |
| [3. Connect the music menu and categories](IMPLEMENTATION.md#3-connect-the-music-menu-and-categories) | Music landing page, prose, nested categories and reusable lists | A reader can reach the detail page from the menu and return to the same row. |
| [4. Connect the indexes](IMPLEMENTATION.md#4-connect-the-indexes) | Role-specific person lists, places, keywords and song occurrences | A named entity links back to the right song even if the occurrence also has a facsimile. |
| [5. Add playback](IMPLEMENTATION.md#5-add-playback) | Accessible controls for the published renditions | Playback works on phones and stops reliably when leaving a song. |
| [6. Migrate links and switch over](IMPLEMENTATION.md#6-migrate-links-and-switch-over) | Legacy links, production checks, documentation and rollback | Both old and new URLs pass the acceptance checks against the staged fork. |

## Where the code belongs

**Maintain the feature in the base repository and enable it only in the Folkdiktning fork.** The deciding factor is how often the fork would need to reconcile edits to shared files. Song navigation touches the route generator, both menus, the index page, named-entity dialogs and browser startup. Keeping those changes upstream lets a maintainer update the integrations and their tests in the same change as an Angular, Ionic or base-app upgrade.

Keep the pages, API adapters, Markdown conventions, menu definition and legacy URL rules together under `src/app/pages/folkdiktning-music/`. Give the fork one switch in the existing menu configuration. The fork should be able to take a new base release without maintaining edits to `src/app/`, `src/main.ts` or prebuild scripts. Keep the actual titles, category order and editorial content in the edition's Markdown.

The base maintainers take on a test obligation for a feature that is normally off. Keep a small enabled Folkdiktning fixture in the base test suite and verify both that fixture and the default configuration on changes to the integration points. There is no need for a general music plugin system or settings for combinations this edition never uses.

## Recommended approach

- **Limit the cost to other editions.** Keep pages, media handling and song requests behind lazy routes. Reuse the recursive menu, Markdown service, index pages, entity dialogs and localization infrastructure. Other forks keep their existing settings, navigation and request patterns. Feature-filtered production builds omit the song routes and their page code. Unfiltered builds retain lazy declarations, with matching and preloading disabled for this feature.
- **Add two read-only API endpoints.** Give the list and detail pages consistent song metadata and filter by entity ID. Keep every legacy endpoint compatible. The endpoints read the corrected edition database.
- **Keep song list requests out of SSR.** Render editorial prose and individual song records on the server, fetch bounded list pages in the browser and publish a sitemap of public song URLs. Evaluate generated list data if staging shows that browser list requests need it. Follow the [rendering and discovery plan](IMPLEMENTATION.md#server-rendering-and-discovery).
- **Reuse the Markdown service.** Keep music under [`md/sv/14 - Musik/`](BACKEND.md#keep-music-in-the-shared-markdown-tree). Give each category a [permanent route name](IMPLEMENTATION.md#category-links) so renumbering a file can leave bookmarks intact.
- **Keep the edition data with the backend.** Use `folkdiktning-files` as the maintained source for Markdown and song originals. Import the production files from `folkdiktning_prod_web`. Publish a versioned release on edition-managed static storage. The new detail endpoint reads a file inventory and returns the available media paths. Preserve existing file URLs and keep about 414 MiB out of the Angular deployment.
- **Keep the published score as the primary view.** Present the JPEG with zoom, preserve the original MIDI, MusicXML and JPEG downloads, and offer native audio playback from a rendition generated from the MIDI. This removes the global third-party player and avoids adding a synthesizer to the shared app.
- **Keep the song ID independent of navigation.** A song can be reached from a category, person, place, keyword, search result or citation. Give it one stable URL. Carry optional list context separately, since a category row and a song record can disagree.

The [Folkdiktning inventory](FOLKDIKTNING.md) records the current category mapping, API examples, file gaps and media release requirements.

## Scope of the first release

Include the two prose destinations, all four index destinations, all 13 Swedish category pages, editorial examples, contextual lists, individual song pages, play/stop, three original downloads and links from named entities. Provide a direct song link for existing search hits that carry a verified song ID. Verify whether the deployed search actually returns these hits before changing its query.

The legacy collection reader also has a separate `song-example` view. Audit its links during B1. Keep collection-reader changes, full song search indexing, interactive MusicXML engraving and editing tools separate from the music menu and standalone pages. Record any live journey that depends on those features before deciding the whole edition is ready to move.

## Responsibilities

| Owner | Work |
| --- | --- |
| Base app | Folkdiktning-specific implementation, route filtering, menu and index integration, legacy URL handling, Swedish UI, accessibility and regression tests in both configurations. |
| Folkdiktning fork | Enable the feature, place Musik in the menu, configure the project for Swedish only, supply the theme and editorial illustrations, and check the staged edition. |
| API maintainers | Add the two read-only endpoints in `digital_edition_api` and test old and new clients against the existing database. |
| Edition editors and media maintainers | Maintain `folkdiktning-files`, review catalogue discrepancies, approve Markdown links and audio, and publish the inventory with the files. |
| Deployment maintainers | Operate the separate API, mount the new files, preserve public aliases, validate responses, monitor failures and rehearse rollback. |

Follow the [base-app architecture](../../DEVELOPMENT.md#application-architecture), [fork configuration guide](../../PROJECT-CUSTOMIZATION.md#navigation-and-enabled-features) and [migration index](../README.md). Move this folder to `completed/` only after implementation and verification.
