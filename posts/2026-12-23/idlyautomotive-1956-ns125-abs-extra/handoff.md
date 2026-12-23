READY posts/2026-12-23/idlyautomotive-1956-ns125-abs-extra

## Story (3 lines)
Bajaj launched the updated Pulsar NS125 today (23 Dec) in three variants: Standard ₹1,00,271, Mid ₹1,07,197, Premium ₹1,10,696 (ex-showroom Delhi).
The ₹1 lakh base bike still has CBS, not ABS. ABS comes with the Mid (+₹6,926), and the Google Maps TFT on the Premium costs another ₹3,499.
idly's angle: ABS on most new two-wheelers (L2) is still only a MoRTH draft, for bikes made from 1 April 2028 (two BIS helmets at purchase too). An earlier January 2026 plan was deferred.

- Cover headline: "Even at ₹1 Lakh, the Base Pulsar NS125 Skips ABS"
- Format: news carousel (cover + 3 detail slides). Christmas special: no.
- Self-score 12 (hook 2, read 2, send 1, keep 2, reply 1, original 2, alone 2). The reviewer's G4 score is 12/14 (gates/scores/idlyautomotive.json). MIN = 12.
- meta.json: story_id null, idly_article false (publish with --no-idly-article). Tag: bajaj_auto_ltd.

## Gates
| id | verdict | what I fixed |
|---|---|---|
| 200723-idlyautomotive-G1 | B (NS125) BUILD, ceiling 12; A (Denza Z + US ban) second choice, ceiling 12; C (Kia 3 lakh) KILL, about 10 | Used ₹ Indian style with "ex-showroom Delhi". Put all 3 prices on one slide. Dropped the "~₹8k/₹13k rise" (only in Autocar India; outgoing price unsettled) and the TVS Raider comparison (no 2nd source). Led the cover with the stake, not the model code. |
| 201455-idlyautomotive-G2G3 | FIX (words), picture PASS | Slide 3 label changed to "Extra Cost of the Mid Variant With ABS". Caption para 3 now says the ₹6,926 step also brings the bigger disc and LED indicators. Question changed to "Would you pay ₹6,926 more for the ABS variant of a 125cc bike?" |
| 201652-idlyautomotive-G4 | PASS 12/14 (send 1, reply 1) | Afterwards I applied the reviewer's optional nit: slide 2 now says "260mm disc", so it no longer splits across lines. I re-rendered and checked it; nothing else changed. |

## Facts and sources
1. The prices: Standard ₹1,00,271, Mid ₹1,07,197, Premium ₹1,10,696, all ex-showroom Delhi.
   - Rushlane, 23 Dec, gives the exact rupees and "Mid variant is Rs 6,926 more expensive than Standard": https://www.rushlane.com/new-bajaj-pulsar-ns125-launch-price-rs-1-lakh-tft-google-maps-ride-modes-12563856.html
   - Autocar India, 23 Dec: "base ... Rs 1 lakh, the middle variant Rs 1.07 lakh ... top variant Rs 1.11 lakh", "All prices are ex-showroom, Delhi": https://www.autocarindia.com/bike-news/updated-bajaj-pulsar-ns125-launched-from-rs-1-lakh-441663
2. The base has CBS and no ABS. Autocar: "Base variant still misses out on single-channel ABS". Rushlane: the Standard has a 240 mm disc with CBS. Both say it has a 5-inch LCD.
3. The Mid adds single-channel ABS, a 260 mm front disc, LED indicators and a panic brake alert (both outlets).
4. Only the Premium gets the 5-inch TFT with Google Maps mirroring. The step from Mid is ₹3,499 (Rushlane; Autocar's ₹1.07 lakh vs ₹1.11 lakh agrees).
5. The engine is unchanged at 12 PS and 11 Nm. Sources: Autocar India, Rushlane, and Bajaj's own spec table at https://www.bajajauto.com/bikes/pulsar/pulsar-ns125. I left out the displacement because the outlets say 124.59cc and Bajaj's site says 124.45cc.
6. Draft rule: ABS on L2 two-wheelers made on or after 1 April 2028, plus two BIS helmets at purchase. It is a draft with 30 days for objections, and the January 2026 plan was deferred.
   - Autocar Professional, 13 Dec: https://www.autocarpro.in/news/india-proposes-abs-for-l2-two-wheelers-from-april-2028-along-with-two-helmets-at-purchase-136546
   - DriveSpark, 15 Dec: https://www.drivespark.com/two-wheelers/2026/government-proposes-mandatory-abs-for-l2-two-wheelers-from-april-2028-088689.html
   - The reviewer also checked it against ACKO Drive and Times Drive.

## Image
- File: _work/2026-12-23-hourly-1956/desks/idlyautomotive/ns125_bajaj_hero.jpg, 4096x2560. It is the hero image of Bajaj Auto's own NS125 page (https://www.bajajauto.com/bikes/pulsar/pulsar-ns125), served from Bajaj's asset host: https://bau-p-001.sitecorecontenthub.cloud/api/public/content/238c86d023a543d1933c79377490368b
- Owner and credit: Bajaj Auto, official product image. Credit "Image: Bajaj Auto" on the cover and as the caption's last line. No watermark.
- What it shows: an orange NS125 in a stoppie on a rooftop at dusk. The rider wears a full-face helmet with a dark visor and cannot be identified. dl.py found 0 faces, so no fp-note was needed.
- Framing: pipeline.framing returned ok, focal [0.5,0.5], zoom 1.0. I used focal [0.36,0.5] so the whole bike sits right of the headline text and the front wheel stays clear of it. Full-bleed, no letterbox.

## Tag
@bajaj_auto_ltd. Evidence: the footer of Bajaj's own page https://www.bajajauto.com/bikes/pulsar/pulsar-ns125 links to https://www.instagram.com/bajaj_auto_ltd/ (through an Instagram login redirect).

## Dropped candidates
- **Denza Z Racing Nürburgring EV record, US Congress ban on Chinese cars to 2042, and Denza's India entry.** G1 ceiling 12, second choice. The record is 6 days old (confirmed 17 Dec), so send would likely be 1. BYD's official press image (byd.com/mea) has text overlaid ("6:50.964", logo), so it can't be a clean cover.
- **Kia India passes 3 lakh in a calendar year; Seltos is 40%.** G1 KILL, about 10. A sales-volume story, and the "EVs sold zero" cover was wrong because the Clavis EV sits inside the Carens figures.
- **V2V draft (vehicles made from 1 Oct 2028).** Dropped before G1: no image of the actual subject, and it is a draft.
- **Also dropped before G1:** TVS Norton Manx R First Edition (GBP 50k, no India launch); Freedom 125 CNG base and mid variants dropped (one source); Mercedes GLE/GLS facelift on 7 Jan (narrow); Mahindra Beacon 2nd teaser (Beacon ran 19 Dec, design details only).
