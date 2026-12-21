# READY (12/14, no slack): @idlyhype 07:56 run, Monday special "Drops This Week" (21-27 Dec)

Post score = per-check min of desk and reviewer = 12/14 (hook 2, read 2, send 1, keep 2, reply 1, original 2, alone 2).
Reviewer: `_work/2026-12-21-hourly-0756/gates/scores/idlyhype-0756-drops-this-week.json` (082212-idlyhype-G4-r1: 12).
Desk self-score: `_work/2026-12-21-hourly-0756/selfscores/idlyhype-0756-drops-this-week.json` (13; reply 2 vs reviewer 1).

Folder: posts/2026-12-21/idlyhype-0756-drops-this-week/ (01-05.jpg, post.json, caption.txt, alt.txt, meta.json)

## 1. Story
Monday special. The week's biggest Jordan/Nike drops with Nike's own dates and US prices, idly's rupee conversions at the
18 Dec close (Rs 92.35/$), and a check of Superkicks and VegNonVeg. Only one pair has an Indian listing.
- 01 cover: "Jordan Made Only 2,300 Pairs of This Cowboy AJ4. It Drops Saturday" (Nike studio image of the pair).
- 02 AJ4 "Bin 23" (JA3588-200): 26 Dec, $355 (about Rs 32,784), 2,300 pairs; bolo-inspired laces, wax stamp, shoe trees;
  not at Superkicks or VegNonVeg today.
- 03 Women's AJ1 High OG "Antique Silver" (IX6373-005): Superkicks Rs 16,995 MRP, "Coming Soon", UK 4-7; global 26 Dec at
  $185 = Rs 17,085, so Rs 90 under the US price. No Indian date is claimed (Superkicks shows none).
- 04 AJ8 "Knicks" (IX8479-010): 24 Dec, $215 (about Rs 19,855); black, safety orange, racer blue; not at the two stores.
- 05 KD 6 "Christmas" (IQ0145-600): 26 Dec, $135 adult (about Rs 12,467); from 2013; not at the two stores.
Format: special (monday_special true, christmas_special false). story_id null, idly_article false. No tag.

## 2. Gates
| gate | outcome | fixes |
|---|---|---|
| 081421-idlyhype-G1-r1 | BUILD A (ceiling 12, 13 with India cover); B IShowSpeed x JR East "Hayabusa" KILL (Japan-only, sold out, India link unconfirmed, no image; ~9); C Christmas gifts by budget KILL (repeats 19/20 Dec; ~10) | no Indian store date for AJ1; drop all Mainstreet reseller prices; date + $ + Rs conversion + rate on slides; cover line as given; Nike studio shot, no rodeo photos |
| 082048-idlyhype-G2G3-r1 | PASS (words and picture) | optional: put the Rs 90 comparison on slide 3 (applied, caption too) |
| 082212-idlyhype-G4-r1 | PASS 12 | none |

## 3. Facts main must re-check (checked 08:00-08:20 IST)
1. Rs 92.35/$ at the 18 Dec close: https://www.thehindu.com/business/markets/rupee-falls-8-paise-to-close-at-9235-against-us-dollar/article71830800.ece ; https://www.freepressjournal.in/business/rupee-slips-to-9235-against-us-dollar-strong-greenback-costly-crude-fuel-third-straight-decline
2. AJ4 "Bin 23" 26 Dec, $355, 2,300 pairs: https://www.nike.com/launch/t/air-jordan-4-bin-23-wild-wild-west ($355.00, Available 12/26) ; https://www.complex.com/sneakers/a/victor-deng/bin-23-air-jordan-4-everything-you-need-to-know ; https://sneakernews.com/2026/12/14/air-jordan-4-bin23-release-date-ja3588-200/
3. AJ1 "Antique Silver" Rs 16,995, Coming Soon, UK 4-7: https://www.superkicks.in/products/jordan-air-jordan-1-retro-high-og-black-antique-silver-smoke-grey-white ; 26 Dec, $185: https://hypebeast.com/2026/12/air-jordan-1-retro-high-og-antique-silver-ix6373-005-release-info ; https://www.soleretriever.com/news/articles/air-jordan-1-retro-high-og-antique-silver-official-images
4. AJ8 "Knicks" 24 Dec, $215: https://www.nike.com/launch/t/air-jordan-8-racer-blue-and-safety-orange ; https://www.complex.com/sneakers/a/victor-deng/air-jordan-release-dates-december-2026-space-jam-jordan-11 ; colourway: https://www.soleretriever.com/news/articles/air-jordan-8-retro-knicks-official-images
5. KD 6 "Christmas" 26 Dec, $135, from 2013: https://www.nike.com/launch/t/kd-6-christmas-light-crimson-and-green-glow ; https://sneakerbardetroit.com/nike-kd-6-christmas-2026/ ; https://sneakernews.com/2026/12/14/nike-kd-6-christmas-2026-iq0145-600/ (Sole Retriever says $130; Nike's page says $135)
6. "Not listed at Superkicks or VegNonVeg today": Superkicks store search (knicks, jordan 8, bin23, bin 23, kd 6) and VegNonVeg search (air jordan 8, kd 6, bin 23) returned none of the three.

## 4. Image, risks, left out
- Image: Nike's studio shot of the AJ4 "Bin 23" pair (image id 034da4f9...), from https://www.nike.com/launch/t/air-jordan-4-bin-23-wild-wild-west , Nike CDN at native 2880x3600 on Nike's light-grey underlay; faces 0; sha256 316fb3e8...; local `_work/2026-12-21-hourly-0756/desks/idlyhype/bin23_pair_grey.jpg`. Credit "Image: Nike". Framing: pipeline.framing ok (upscale 0.38); used focal [0.5, 1.0], zoom 1.08. No tag: Nike's page names no brand handle.
- Risks: exactly 12, no slack. Live listings: if Superkicks changes the AJ1 price/status, or either store lists the AJ8/KD 6/Bin 23 before posting, slides 2-5 need a fix (new G2 + G4). The Rs 90 comparison rests on the 18 Dec close; if main uses a newer rate, re-check slide 3 bullet 3 and the caption. checkcopy shows a false-positive TN-baseline warning (The Hindu in Sources).
- Left out: Mainstreet pre-order asks (AJ8 Rs 29,999, KD 6 Rs 19,399; reviewer: single reseller); Kobe 6 "Coals" (date unclear across outlets); Fugazi x NB, Caitlin 1, AF1 Street Souk (no second source checked, low India interest). Hypebeast pages returned empty to WebFetch; its headlines came via WebSearch. Nike.in could not be read (bot block), so the card names only Superkicks and VegNonVeg.
