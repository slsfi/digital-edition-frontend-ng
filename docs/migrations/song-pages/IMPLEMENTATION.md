# Folkdiktning frontend implementation plan

**Start after [B4](BACKEND.md#b4-verify-the-backend-before-frontend-work).** Use the separate API's verified base URL, Markdown IDs, sample responses and media paths. Follow the [maintenance decision](README.md#where-the-code-belongs) and [delivery order](README.md#delivery-order). Implement all frontend changes and tests in the base repository. Keep each phase buildable with the default configuration. Preserve standalone Angular and Ionic components, zoneless updates and the current SSR setup. Leave hydration disabled.

## 1. Gate the routes

**Goal** — Folkdiktning enables the complete Musik section through its ordinary fork settings. Other editions require no changes.

Use small, reviewed B4 fixtures for the [category, detail and occurrence cases](FOLKDIKTNING.md#cases-requiring-explicit-handling). Include null fields, newlines, alphanumeric numbers, a missing song, disputed metadata, an example outside its category and a song with just a score. Use synthetic data for large lists. Keep private data and the production media corpus out of test fixtures.

Use one explicit switch, `component.mainSideMenu.items.folkdiktningMusic === true`. The existing menu keys already determine order. Put this key where Musik belongs in the fork. The same switch controls the top button, both song routes, index integration, song occurrences, legacy links and sitemap entries. Omitted or false means off. Never infer activation from the hostname, project name or project ID.

Add `folkdiktningMusic: true` to the existing menu items in the fork's [project configuration](../../../src/project/config.ts), alongside its [Swedish-only edition settings](FOLKDIKTNING.md#what-the-legacy-site-uses). The API supplies project-relative media paths. No separate frontend setting for file hosting is needed.

Keep the fixed edition conventions under `src/app/pages/folkdiktning-music/`. Define the menu sequence, the roles `playman` and `recorder` and the song-only occurrence behavior there. Category titles, order and membership come from the backend.

Use the following boundaries within that directory.

| Code | Dependencies and callers |
| --- | --- |
| Feature check, navigation definition and legacy URL helpers | Small functions that the shared shell can call. Keep these independent of page components, player code, HTTP services and the song catalogue. |
| `music.routes.ts`, landing, category and song pages, list and score components | Lazy imports from the two canonical route blocks. Use direct imports within the feature so a shared menu import cannot pull in a page through a barrel file. |
| Song service, response models, Markdown marker parser and media handling | Used by the lazy pages. Place regression specs beside the implementation. Keep the shared Markdown parser unaware of song markers. |

### Category links

Follow the [article page](../../../src/app/pages/article/article.page.ts) precedent of separating `routeName` from the Markdown ID. Use one small JSON file in the feature directory for the [B4 mapping](BACKEND.md#keep-music-in-the-shared-markdown-tree). Read it through a typed helper in Angular and use the same file in the sitemap script. Load it only for enabled editions. The menu, pages, legacy URL converter and sitemap must agree without separate lists of IDs.

Define the landing ID (`14-01`), tradition ID (`03-03`) and category root (`14-02`) once. Store only the final two digits of each current category ID under that root. The first entry maps both old links for Avskedsceremonier to the same page.

```json
{ "routeName": "avskedsceremonier", "legacyNode": "04-01", "legacyFilter": "avskedsceremonier", "leaf": "01" }
```

Seed the 13 permanent route names from the [legacy filter values](FOLKDIKTNING.md#content-and-api-checks), preserving Swedish characters. Encode each URL component once. A change to a heading, filename or live filter must never regenerate a published route name. The current Markdown marker still controls the song query. Prose and title edits require no frontend release. Adding or renumbering a category requires updating the map and deploying it with the matching files.

### Routes and generation

| App-relative URL | Implementation and meaning |
| --- | --- |
| `/music` | Lazy `pages/folkdiktning-music/music.routes.ts`, empty child. Show the landing Markdown and links to the music destinations. |
| `/music/category/avskedsceremonier` | Child `category/:routeName`. Resolve the name to a current Markdown node through the map. |
| `/about/03-03` | Reuse the existing About route for the tradition article. Retain the route even if the ordinary About menu is hidden. |
| `/song/32538?category=avskedsceremonier` | Lazy standalone `pages/folkdiktning-music/song/song.page.ts`. Canonical path `/song/32538`. The optional category identifies the return list. |
| `/index/persons?role=playman`, `/index/persons?role=recorder`, `/index/places`, `/index/keywords` | Existing index route with a new optional person filter. Keep the existing `?id=…` entity dialog behavior. |

1. In [app.routes.ts](../../../src/app/app.routes.ts), put `music` with `loadChildren` and `song/:songId` with `loadComponent` before `**`. Use `data: { preload: 'off' }` on the lazy boundaries. Start with small working page shells. Use `authGuard` on both like the index and collection routes. This permits public SSR on Folkdiktning and follows protected rendering when auth is enabled. Keep About's public-content policy in mind for other editions.
2. Use a lightweight `canMatch` guard on both routes that returns false when disabled, allowing the existing wildcard to handle direct requests. Development and unfiltered builds retain the canonical routes. Update the explicit guard imports in `renderRoutesFile()` in [prebuild-generate-routes.js](../../../prebuild-generate-routes.js) when emitting routes that reference the guard.
3. Map the exact top-level keys `music` and `song/:songId` to `mainSideMenuItems.folkdiktningMusic === true` in [getRouteIncludeByPath()](../../../prebuild-common-fns.js). Include `index/:type` and `about` when their existing rules or the Folkdiktning switch require them. Preserve the existing unfiltered mode. Only top-level blocks can be filtered. Regenerate with `npm run generate-routes` and leave both ignored files unedited.
4. Share a small enabled fixture between route and integration tests. Test the same missing, false and true values in the Node generator and Angular guard. Check that the normal base configuration and the fixture differ only in documented project settings. No global MIDI script, font, stylesheet, catalogue or media copy.

**Exit checks** — Cover the following matrix in [parser tests](../../../scripts/test-prebuild-generate-routes.js), [route recognition](../../../src/app/app.routes.spec.ts), separate guard tests and production builds. The recognition suite strips guards.

| Music enabled | Feature filtering | Expected outcome |
| --- | --- | --- |
| Missing or false | On | Both route blocks and their lazy imports disappear. No music menu, song requests, player or song page chunks in browser or server output. |
| Missing or false | Off, or development | Canonical declarations remain. No preloading, music requests or links. Direct browser navigation reaches the wildcard. |
| True | On | Both routes and both menu entry points are available. Required index and About paths survive even if their own menu slots are hidden. No unknown-path warnings. |
| True | Off, or development | Same Folkdiktning journeys and menu behavior. |

Repeat the generator checks with auth on and off to protect the base app's existing rendering rules. Check generated client paths for guarded routes including `music/**`, the server wildcard, deterministic output and successful TypeScript compilation. With auth on and filtering off, Angular may serve a client shell before runtime matching. Verify the browser result separately. Compare the default build with a baseline and record the cost of the small shared integrations. With filtering off, unused lazy chunks may still be emitted. Verify in the browser that other editions never download them.

## 2. Build the first song page

**Goal** — Open a song by ID on desktop or mobile even when lists or one of its files are unavailable.

### Data and navigation

- Add typed list, detail and media response models and pure adapters beside the feature. Use an injectable `SongService` with Angular `HttpClient` and the existing backend URL convention. Validate positive integer IDs before fetching the proposed `GET {backendBaseURL}/{projectNameDB}/songs/{id}`. Verify the returned ID. Do not fetch a list to resolve a direct link.
- Map `song_volume`, `song_number` and `song_variant` as display data. Preserve letters, diacritics and meaningful zeroes. Avoid appending a variant already in the number. Preserve `song_original_id` for the [media association](FOLKDIKTNING.md#transition-and-target-service). Empty `song_name` is normal. Trim empty values and verify placeholders such as page number `"0"` with editors before suppressing them.
- Use the detail response's `media` field. Render links for the available files and Swedish explanations for unavailable formats. If the inventory is unavailable, `media: null` lets the page offer a retry while retaining the metadata. Keep this failure distinct from an explicitly absent format.
- Observe the ID and optional context independently. Use `distinctUntilChanged`, `switchMap` and signals or the async pipe so navigating between songs cancels stale work. Reset the old image, errors and player on ID change. A context-only change should leave the detail intact. Keep caches bounded and scoped to the application or request.
- Use [DocumentHeadService](../../../src/app/services/document-head.service.ts) to set the title on direct navigation and after route reuse. It already strips query parameters from canonical URLs. Test Swedish-prefixed and unprefixed URLs and Open Graph links. Avoid overwriting the song title when a menu ancestor expands.
- Handle invalid or absent songs with accessible missing-page content and HTTP 404 via nullable `RESPONSE_INIT`, following [PageNotFoundPage](../../../src/app/pages/page-not-found/page-not-found.page.ts). The live missing-ID response is a 404 with `msg`. Give network failures a retry action and a suitable SSR error status. Isolate score, playback, contextual list and download errors from the main record.

### Reader layout

| Area | Desktop | Narrow screen |
| --- | --- | --- |
| Orientation | Breadcrumb with a real category or entity return link, one heading with the title and catalogue reference. For 32538 show **VIA3 29**. | Same order, wrapping long titles. A direct visit has a link to Musik. |
| Score | Give the score most of the width. Fit it to the column, reserve its dimensions, and offer zoom, reset and open-original links. Preserve aspect ratio. | Full-width score first. Keep horizontal panning inside the enlarged view. Include keyboard controls and a way to leave zoom without losing focus. |
| Listen and save | Place a labelled player and compact **Ladda ner** links for MIDI, MusicXML and JPEG next to the score. Indicate the file type and size when known. | Stack or wrap the controls under the image with comfortable tap targets. Avoid a fixed panel covering the score. |
| Record | Use a compact definition list for performer and recorder with birth names, type, subtype, landscape, place, year, repository, signature, volume, number and page. | Put the same facts after the controls. Hide empty rows and allow long values to wrap. |
| Text and further songs | Give notes, comments and lyrics their own readable sections with line breaks. Put the contextual list below them. | Same reading order. Make the current song and return link easy to find. |

Use semantic links and buttons with visible focus, meaningful score alt text and a caption. Include text alternatives available from the edition. Render API strings as text. Use shared [theme variables](../../THEMING.md), component-scoped SCSS and central [icon registration](../../../src/ionicons-polyfill.ts). Keep Folkdiktning colors and artwork in the fork.

Write the feature's own headings, actions, errors, empty states and accessible names in Swedish within its templates or label constants. Use Swedish collation. Reuse the base app's translated controls wherever available. Keep its existing i18n conventions for shared UI. No other locale, language switcher, fallback language or parallel translation catalogue is needed for the music feature.

**Exit checks** — Exercise 32538, 32435, a named song, a multi-page candidate, missing media, bad IDs, API failure and rapid ID changes. Inspect the SSR HTML for the heading, metadata and real links. Check keyboard access, 200% zoom, mobile reflow and a failed image. Capture desktop and phone screenshots for review.

## 3. Connect the music menu and categories

**Goal** — Reach a song from the editorial text or the list and return without losing context.

1. Register a `folkdiktningMusic` getter in [MainSideMenuComponent](../../../src/app/components/menus/main-side/main-side-menu.component.ts). Have the feature's navigation helper return existing recursive `MainMenuNode` objects. Build **Musik** with **Musikvolymerna**, **Finlandssvensk spelmanstradition**, the four indexes from phase 4, then **Låttyper** and its children. Use the same switch to add the [top-menu](../../../src/app/components/menus/top/top-menu.component.ts) link to `/music`. Keep unfinished index destinations hidden until phase 4.
2. Use [MarkdownService](../../../src/app/services/markdown.service.ts) to request `sv-14-01` on the landing page and `getMenuTree(locale, '14-02')` for the category menu, using the IDs from the feature definition. Its current ID stripping mutates objects in the cached tree. Clone the selected subtree or map it immutably before stripping prefixes. Test repeated lookups and concurrent About, article and music requests. Catch menu errors locally so a failed subtree cannot remove the rest of the navigation. Never fetch all category bodies to build the menu.
3. Use menu order and titles from the tree. Map the locale-free IDs to [category links](#category-links). Open ancestors on deep links, including the originating category on a song. Highlight the actual category page with `aria-current` only when it is current. Resolve the shared tradition link consistently if also listed under About. Preserve mobile menu closing and keyboard expansion.
4. Resolve the route name and validate its Markdown ID against the category tree. Return 404 for an unknown name. Fetch the raw Markdown once with `getMdContent(locale + '-' + id)`. Extract only the two recognized leading [markers](FOLKDIKTNING.md#content-and-api-checks) with a small tested parser. Accept CRLF, surrounding whitespace and Swedish characters. Never evaluate comment text. Strip those markers, normalize known internal links and use `parseMd` with Angular's sanitized HTML binding. Preserve headings, photographs, captions, footnotes and ordinary fragments. Ensure one page heading. If a marker is missing or ambiguous, retain the prose, report the issue and skip the affected feature. Never turn a malformed marker into an unfiltered query.
5. Add a paginated category request using `GET {projectBase}/songs` with `HttpParams` for `category`, `limit` and `offset`. Pass the marker value intact. Use `song_id` for navigation, `song_original_id` for matching the example and `song_name` for the optional title. Display the formatted reference, type, place/region, performer and recorder from the new summary. Make the title a direct link and give secondary entity links independent controls.
6. Reuse a standalone deferred song list on category and detail pages. Start its request inside the browser component when the list is reached. Append pages in API order, track rows by the unique `song_id` and offer a keyboard-operable **Visa fler** while `next_offset` is available. Report how many rows are shown. Distinguish loading, empty and failed lists and let users retry without reloading the prose.
7. Carry `?category=avskedsceremonier` through sibling links. Resolve it through the same category model, independently of `song_type`. Reuse loaded pages where possible. Mark the current song by verified ID and the editorial example by stem as separate states. Restore visible pages, scroll and focus on return. An invalid or empty context leaves the song usable.

**Exit checks** — Verify all 13 mappings, especially the long heading for `hamburgska`, the combined Polka heading, accented names and the example outside its list. Renumber a fixture and update its lookup. Verify that menu links, bookmarks, return links and sitemap URLs stay unchanged and fetch the correct text. Compare against the legacy 27-row Avskedsceremonier and 671-row Polska samples. Explain differences in counts and test returning to a late row. Test direct entry, Back, Forward, open in new tab, missing Markdown, an empty tree and no stale rows after fast navigation.

### Server rendering and discovery

- **Render the primary page content on the server.** Send the category heading, editorial prose and real links to editorial examples in the HTML. Send the individual song heading, catalogue text, score source and download links on a direct song request. Keep the song detail lookup scoped to one ID. Render a normal category return link when the route carries that context.
- **Load the lists in the browser.** Start category and related-list requests inside the deferred component. Moving markup to `@defer` leaves any eagerly subscribed parent request intact. This app's SSR renders the placeholder and the browser starts the list. Keep the existing hydration setup. Verify in raw HTML and a request trace that a category or song SSR request makes zero song-list calls, even with a context query. [Angular deferred loading](https://angular.dev/guide/templates/defer).
- **Make songs discoverable by their own URLs.** Generate the sitemap from every eligible public song ID, including standalone records without category membership. Keep editorial examples as ordinary links. Crawlers can discover the detail pages without opening **Visa fler**. Test a song outside the first list page directly from its sitemap URL. [Google sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview).
- **Use crawlable list pages if complete category membership becomes a publication requirement.** A sitemap lists song URLs. Category-to-song links belong on separately addressable list pages if crawlers or readers need to traverse every membership. Give those pages real next and previous links and consider serving generated pages if SSR cost warrants it. Google advises against relying on user interactions to expose list entries. [Google pagination guidance](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading).

## 4. Connect the indexes

**Goal** — Let readers browse by Spelmän, Upptecknare, Platsregister and Ämnesord, then follow a song back to its source.

- Extend [MainMenuNode](../../../src/app/models/menu.models.ts) and its link binding with optional query parameters. Include the role in matching and expansion. The current menu receives path segments only. Pass the relevant query state from [AppComponent](../../../src/app/app.component.ts) and close the mobile menu on a role change. Avoid reopening or resetting the list for an unrelated `id` change.
- In [IndexPage](../../../src/app/pages/index/index.page.ts), observe type and validated role together. Accept only the two Folkdiktning roles and only when this feature is active on the person index. Apply the role before the first request and keep it through search, clearing optional filters and pagination. Reset cursors and cancel stale requests on role changes. [NamedEntityService](../../../src/app/services/named-entity.service.ts) already maps `filterPersonTypes` entries to `type.keyword`. Test both roles against the fork's actual search index. Skip the absent `12-xx` index introductions for these Folkdiktning destinations. Preserve ordinary index behavior when disabled, even with `?role=playman` in the URL.
- Use verified `links` from the [API response](API.md#proposed-contract). Link performers and recorders to persons, places to the place index and tags to keywords using `?id=…`. Keep `modal.namedEntity.showOccurrences` enabled in the fork. Preserve the role when closing a dialog.
- Folkdiktning's legacy `SingleOccurrenceType` is `song`. For people, places and keywords fetch pages from `GET {projectBase}/songs` in the browser with one numeric `subject_id`, `location_id` or `tag_id` filter. Use the same query for the dialog and contextual list. This avoids inferring song IDs from generic occurrences or matching people by name.
- In the [occurrence accordion](../../../src/app/components/occurrences-accordion/occurrences-accordion.component.ts), add a small gated branch for these three entity types. Have [NamedEntityService](../../../src/app/services/named-entity.service.ts) request the compact summaries and render direct links by `song_id`. Share the filter and link builders with the lazy feature. Keep the full page, score and player out of the dialog's imports. Preserve the existing endpoint and text/facsimile grouping for all other cases.
- Carry a validated entity type and ID as optional song context, for example `/song/32435?subject=11224`. Build the return link and related list from that entity. Dismiss the modal without rewriting the destination. For an old role, location or tag token without an ID, resolve it only when the detail supplies one unambiguous matching link. Otherwise keep the standalone song. Existing search hits with a verified song ID can link directly to the detail page.

**Exit checks** — Test both roles in one session, repeated event associations yielding a single song, unknown IDs, modal close, Back and direct entity links. Subject 11224 should lead to song 32435. Verify a place and keyword round trip. With music disabled, unchanged requests and links must pass the existing index and occurrence tests.

## 5. Add playback

**Goal** — Preserve listening without a global player or audio work during SSR.

1. Use the audio renditions verified in B4. Check the browser playback against the approved examples from each volume and confirm that the original MIDI is still downloadable.
2. Publish the playback URL only after validation. Use native `<audio controls preload="none">` with a Swedish accessible name, a clear stop/reset action and a short explanation that this is a synthesized rendition. Start on user interaction. Expose loading, playing, paused, ended and error states from actual media events. Handle failed playback and retry without disabling downloads.
3. Pause and reset on song changes, Ionic page leave and destruction. Ionic may cache a page without destroying it. Clean up listeners and ignore late events. Keep DOM and audio APIs browser-only. Serve no audio bytes on a category page or during SSR. If rendering quality fails review, evaluate a self-hosted player loaded only on first interaction inside the lazy feature before cutover.

**Exit checks** — Listen on desktop, iOS Safari and Android Chrome. Verify seek, stop, replay, natural end, rapid navigation, missing files and a failed request. Only one song may play at once. Check all three downloads independently for filenames, byte integrity and expected content.

## 6. Migrate links and switch over

**Goal** — Preserve saved citations, verify production behavior and allow rollback.

### Compatibility

Update the edition's backend Markdown links at content migration time. Preserve original texts and audit every rewritten target. Use the same reviewed mapping for old bookmarks. URL fragments never reach nginx or SSR.

Add a small guarded call in the **base app's** browser entry [main.ts](../../../src/main.ts) before Angular's blocking initial navigation. Only run it when Folkdiktning music is enabled and a legacy `#/` fragment is present at `/` or `/sv/`. Keep the pure URL conversion and its tests in the feature directory. Replace the history entry with a local path respecting the Swedish base href. Preserve ordinary anchors and reject malformed IDs, unknown destinations and external redirect targets. Test that the same hash causes no rewrite on a disabled build. The fork should have no bootstrap patch.

| Legacy fragment | New destination |
| --- | --- |
| `#/music`, `#/content/sv-09` | `/music` |
| `#/content/sv-03-03`, `#/content/sv-04-01` | `/about/03-03`, `/music/category/avskedsceremonier` respectively. Resolve all 13 old category nodes through the [category map](#category-links). |
| `#/song/32538/avskedsceremonier` | `/song/32538?category=avskedsceremonier` using the same map. |
| `#/song/32466/all` or an absent filter | `/song/32466`. Do not send `category=all` or auto-load the whole catalogue. |
| `#/song/{id}/{filter}` | Decode once. Map known category filters to route names, role/place/tag tokens to the phase 4 context and other approved API filters to a contextual list. For unknown filters keep the valid song ID alone. |
| `#/result/subject/11224`, `#/result/location/{id}`, `#/result/tag/{id}` | `/index/persons?id=11224`, `/index/places?id={id}`, `/index/keywords?id={id}`. |
| `#/person-search/subject/playman`, `#/person-search/subject/recorder`, `#/places`, `#/tags` | Corresponding role-filtered persons, places and keyword indexes. |

Test embedded links in prose, including the protocol-relative citation for song 31191 in `sv-03-05`. Use real locale-aware anchor URLs in rendered Markdown so copying links, opening new tabs and normal fragments work. A hash visit initially receives the root document. A direct visit to the new public path must return the actual song in SSR HTML.

### Verification and release

- Extend [sitemap generation](../../../prebuild-generate-sitemap.js) for public music destinations using the Swedish category tree and all pages of the unfiltered `GET /fsfd/songs` response. Collect the IDs at release time, verify completeness and use canonical detail URLs. Exclude query variants and protected routes. Generate no music URLs or requests for disabled forks.
- Use the Node and npm versions in [package.json](../../../package.json). Run `npm run generate-routes`, `npm run test:routes-parser`, `npm run test:ci -- --include=src/app/app.routes.spec.ts`, `npm run test:ci` and `npm run test:source-encoding`. Run `npm run extract-i18n` and review translations if shared translatable strings change. If collection-menu generation changes, run `npm run test:static-collection-menus`.
- In base CI, keep the default checks and run a Folkdiktning journey using a test configuration and local API fixtures. Cover startup from an old hash, a category, a song, an entity and the return link. Check that the normal configuration ignores the same hash, role and song data. Run both cases when the router, menus, Markdown service, index, entity dialogs or feature code changes. This catches upgrade regressions without a live backend or a separate fork patch.
- For both the enabled staging fork and an unchanged disabled fork, run `npm run build:ssr`, `npm run test:build-output`, then `npm run serve:ssr` and `npm run test:ssr:smoke` in another terminal. Supply a Swedish-only `--cases-file` for Folkdiktning. Check `/sv/song/32538` and `/song/32538`, SSR status, metadata, missing media, absence of the language button and a single emitted locale. Keep the other build's existing locale checks and test its disabled wildcard. Exercise browser hash navigation separately through staging nginx.
- Capture before/after screenshots, keyboard and screen-reader results, representative response sizes and audio checks. Reconcile all 13 examples and the asset report. Require an editorial decision for discrepancies, including documented exceptions. Confirm media aliases and simultaneous old/new access before switching traffic.
- Update [development](../../DEVELOPMENT.md) with architecture and tests, [project customization](../../PROJECT-CUSTOMIZATION.md) with fork settings, [deployment](../../DEPLOYMENT.md) with hosting and rollback steps and the unreleased [changelog](../../../CHANGELOG.md) with shipped behavior. Leave published entries intact.
- Verify the staged fork against the separate API and matching B4 media release. Finish the [remaining edition checks](BACKEND.md#track-the-remaining-edition-files-separately) before switching the public frontend. Monitor song 404s, asset failures, API errors, playback failures and SSR latency against staging and the prior site. If core journeys fail, restore the previous frontend with its original API and assets. Retain that deployment until the migration is accepted.

**Done** — The supplied bookmark, full menu journey, index round trips, playback and downloads work on the production candidate. Compare the fork with the base release and confirm that music required no fork changes to application code or build scripts. A filtered fork without songs ships no feature pages or media. The owners have a tested rollback path and a list of any remaining edition-wide dependencies.
