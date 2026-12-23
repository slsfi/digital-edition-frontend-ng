# Audit of the 41 songs without a linked event

This audit compares the supplied database export with the public song records, historical JSON and song table of contents in `fsfd_files`, and the MIDI, MusicXML and JPEG files in `folkdiktning_prod_web/project_files_web/assets/`. The group consists of 15 VIA1 records, 21 VIA2 records and five VIA3 records. All 41 public detail responses returned the expected numeric ID and catalogue key. The historical `toc/songtypes.json` contains none of the 41 exact keys.

The groups below describe filenames and source evidence. Confirm the attribution and media against the printed edition before creating source events, attaching a facsimile or renaming files. The [pre-migration data correction step](BACKEND.md#before-implementation-correct-the-source-data) uses this audit as a checklist.

| Production media finding | Songs |
| --- | ---: |
| All three formats on the catalogue stem | 18 |
| MIDI on the catalogue stem, with all three formats on the corresponding Swedish stem | 3 |
| MIDI and MusicXML on the catalogue stem, score missing or under a different filename | 2 |
| Files only under another stem with the same volume and number | 18 |
| Total | 41 |

## Complete media and historical metadata

These 12 records have all three formats under the case-normalized catalogue key. The historical JSON agrees on the printed number, tune type, performer, recorder and place. All 12 historical volume references end at `sid.` without a page number. The public detail responses return `0` for the printed page. This pattern gives the edition a place to investigate missing facsimile references. It does not establish why the events are absent.

| Song ID | Catalogue key | Type |
| ---: | --- | --- |
| 30526 | `VIA1_1100` | polonäs |
| 30784 | `VIA2_257` | vals |
| 30917 | `VIA2_390` | vals |
| 30977 | `VIA2_450` | vals |
| 31263 | `VIA2_736b` | polka |
| 31340 | `VIA2_813b` | polka |
| 31341 | `VIA2_814a` | polka |
| 31818 | `VIA2_1291` | masurka |
| 31945 | `VIA2_1417` | fyrkantsdanser |
| 32356 | `VIA3_226f` | skålar |
| 32405 | `VIA3_276` | skålar |
| 32413 | `VIA3_284` | skålar |

VIA2 1417 has an editorial note explaining that the audio and printed versions differ in the sequence of movements. Preserve that note when documenting the source media. [VIA2 1417 detail](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/31945).

## Swedish suffixes

The first six records have MIDI, MusicXML and JPEG files on the catalogue stem. The other three have Swedish suffixes in the JPEG and MusicXML names and MIDI files under both spellings. Each MIDI pair has the same ordered note-on pitches and different file bytes. Compare playback and provenance before choosing the maintained original.

| Song ID | Catalogue key | Production stem for all three formats | Other production MIDI |
| ---: | --- | --- | --- |
| 29915 | `VIA1_488å` | `via1_488å` | — |
| 29916 | `VIA1_489ä` | `via1_489ä` | — |
| 29917 | `VIA1_490ö` | `via1_490ö` | — |
| 29943 | `VIA1_516åå` | `via1_516åå` | — |
| 29944 | `VIA1_517ää` | `via1_517ää` | — |
| 29945 | `VIA1_518öö` | `via1_518öö` | — |
| 29815 | `VIA1_388ao` | `via1_388å` | `via1_388ao.mid` |
| 29816 | `VIA1_389ae` | `via1_389ä` | `via1_389ae.mid` |
| 29817 | `VIA1_390oe` | `via1_390ö` | `via1_390oe.mid` |

The follow-up database lookup returned no events for the literal descriptions `via1_388å`, `via1_389ä` or `via1_390ö`, ignoring case and surrounding spaces. This covers the Swedish spellings omitted from the first lookup. If the edition adds these polskas to the browsing lists, create the verified associations in the source database using the existing song IDs and publication 2201. Review the catalogue and media spellings separately.

## Two scores requiring review

| Song ID | Catalogue key | Finding |
| ---: | --- | --- |
| 30046 | `VIA1_619n` | Matching MIDI and MusicXML. The production JPEG directory has no score under that stem or another stem with the same volume and number. The public detail gives printed page 278. |
| 31934 | `VIA2_1406` | Matching MIDI and MusicXML. Inspect the score labelled `via2_1406, på hälft.jpg` against printed page 465 and its continuation before publishing it. |

## Media under a different stem with the same volume and number

These 18 records have no production match on their exact catalogue stem. Unless noted, the alternate stem has a MIDI, MusicXML and JPEG. Use each row as a lead for checking the printed number and music. A shared number can cover different variants or movements.

| Song ID | Catalogue key | Production file stem and evidence |
| ---: | --- | --- |
| 29658 | `VIA1_231` | `via1_231c`. The detail references 231c among related numbers. Check printed page 100. |
| 30258 | `VIA1_831e` | `via1_831c` |
| 30324 | `VIA1_898e` | `via1_898c` |
| 30499 | `VIA1_1073e` | `via1_1073c` |
| 30781 | `VIA2_254b` | `via2_254c` |
| 30849 | `VIA2_322` | `via2_322a` |
| 30957 | `VIA2_430` | `via2_430a` |
| 31164 | `VIA2_637` | `via2_637a` |
| 31333 | `VIA2_806` | `via2_806b` |
| 31424 | `VIA2_897` | `via2_897a` |
| 31615 | `VIA2_1088e` | `via2_1088c` and extra JPEG `via2_1088c_1.jpg` |
| 31669 | `VIA2_1142` | `via2_1142a` |
| 31720 | `VIA2_1193e` | `via2_1193c` |
| 31884 | `VIA2_1356_b` | `via2_1356` belongs to version I, song [31883](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/31883). Song [31884](https://folkdiktning-api.sls.fi/digitaledition/fsfd/song/31884) is version II, played by Berndt Brinkas and recorded by Carl Hildebrand. Locate its own media. |
| 31910 | `VIA2_1382` | `via2_1382b` |
| 32040 | `VIA2_1512` | `via2_1512a` |
| 32203 | `VIA3_73f` | `via3_73g` |
| 32495 | `VIA3_366` | `via3_366a.jpg` and `via3_366b.jpg` show different parts of a kadrilj. Check them against printed page 194 and its continuation. The production checkout has no MIDI or MusicXML for number 366. |

## Priorities for source correction

1. Verify the printed page and intended browse associations for the 12 records with complete media and corroborating historical metadata.
2. Verify the browse associations for the three polskas with split filename spellings. Resolve their paired MIDI files before publishing a canonical file set.
3. Check the printed notation for conflicting suffixes, both score cases and any multipart tunes. Resolve the media association separately from the decision to list the song under a category, person, place or keyword.
