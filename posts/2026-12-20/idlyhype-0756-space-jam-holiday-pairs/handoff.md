# READY (12/14, no slack): @idlyhype 07:56 run, Christmas special: holiday Jordans and collabs at Indian retail

Post score = per-check min of desk and reviewer = 12/14 (hook 1, read 2, send 1, keep 2, reply 2, original 2, alone 2).
Reviewer: `reviewer-score.json` in this folder (082911-idlyhype-G4-r1). Desk self-score:
`_work/2026-12-20-hourly-0756/selfscores/idlyhype-0756-space-jam-holiday-pairs.json` (same numbers).

Folder: posts/2026-12-20/idlyhype-0756-space-jam-holiday-pairs/ (01-05.jpg, post.json, caption.txt, alt.txt, meta.json)

## 1. Story
Christmas special (idlyhype 2 of 4 after this): the season's big releases are still listed at retail by two Indian
sellers, with idly's same-morning two-store check and a retail-vs-resale check inside India (not India vs US).
- 01 cover: "The Space Jam Jordan 11 Turns 30, and Indian Stores Still List It at ₹20,295" (Nike product image).
- 02 AJ11 Retro OG "Space Jam" CT8012-900: ₹20,295 MRP at Superkicks and VegNonVeg; colourway from the 1996 film.
- 03 AJ3 Retro "Not Nice List" IF4396-001: ₹19,295 MRP at both; Christmas-season pair named for Santa's naughty list.
- 04 adidas x Pharrell Adistar Jellyfish ₹29,999 and Puma x Represent Deviate Nitro Elite 4 ₹21,999, same MRP at both.
- 05 idly's maths: AJ3 "Not Nice List" at UK 9: retail ₹19,295; Dawntown ₹22,299; Hype Elixir ₹22,790 (+₹3,004 to
  +₹3,495). Neither of the two lists the 2026 Space Jam 11.
Format: christmas. story_id null, idly_article false. No tag (no Jordan/Nike handle linked on the Nike pages checked).
No item repeats the 19 Dec Gift Guide; not called a gift guide; no shop links, countdowns or size counts on the cards.

## 2. Gates
| gate | outcome | fixes |
|---|---|---|
| 081343-idlyhype-G1-r1 | BUILD A (ceiling 12); B Human Made sell-out KILL (one seller, no image); C Complex Best Sneakers 2026 India resale KILL (9) | new cover image (toe-on newsroom shot fails); no countdown or expiring stock claim on cover; no AJ11 release date unless 2 sources agree; both sellers' wording per price; no size counts; an idly comparison slide; one-word own-week question; tag only if confirmed |
| 082037-idlyhype-G2G3-r1 | FIX (words), picture PASS | slide 4 label covered only one of two products; slide 5 "₹0 gap" not a finding: replace with Indian resale vs retail at two resellers |
| 082644-idlyhype-G2G3-r2 | PASS | slide 5 label to name the shoe ("Resale Over Retail: Air Jordan 3 'Not Nice List', UK 9"); keep the Space Jam cover |
| 082911-idlyhype-G4-r1 | PASS 12 | none; re-check all four pairs are still listed at both stores just before publishing (cover says "Still List It") |

## 3. Facts main must re-check (live listings; checked 08:17, re-checked 08:28 IST)
1. AJ11 "Space Jam" CT8012-900 ₹20,295 MRP incl. all taxes: https://www.superkicks.in/products/jordan-air-jordan-11-retro-og-space-jam-multi-color-varsity-royal-white-black ; https://www.vegnonveg.com/products/jordan-air-jordan-11-retro-multi-colorvarsity-royal-white-black
2. Space Jam turned 30 this year; the AJ11 colourway is from the 1996 film: https://about.nike.com/en/newsroom/releases/jordan-brand-celebrates-30-years-of-space-jam-inspiring-a-new-generation-to-reach-for-greatness ; https://www.complex.com/sneakers/a/victor-deng/air-jordan-11-space-jam-2026-retro-everything-you-need-to-know
3. AJ3 "Not Nice List" IF4396-001 ₹19,295 MRP: https://www.superkicks.in/products/jordan-air-jordan-3-retro-not-nice-list-black-black-challenge-red-off-noir ; https://www.vegnonveg.com/products/jordan-air-jordan-3-retro-og-blackchallenge-red-off-noir (naughty-list theme: https://www.sneakerfreaker.com/releases/air-jordan-3-not-nice-IF4396-001-price-buy-release-date ; https://sneakernews.com/2026/07/21/air-jordan-3-not-nice-if4396-001/)
4. AJ3 UK 9 resale asks: Dawntown ₹22,299 https://www.dawntown.co.in/products/nike-air-jordan-3-retro-not-nice ; Hype Elixir ₹22,790 https://hypeelixir.com/products/nike-air-jordan-3-retro-not-nice (Superkicks UK 9 at ₹19,295 available: the .js of the Superkicks URL in item 3). Dawntown's UK 8.5 is ₹19,199 (below retail), so the slide is strictly "at UK 9".
5. Jellyfish ₹29,999 and Represent Nitro Elite 4 ₹21,999: https://www.superkicks.in/products/adidas-pw-adistar-jellyfish-auburn-timber-yellow ; https://www.vegnonveg.com/products/adidas-originals-x-pharrell-williams-adistar-jellyfish-auburntimber-yellow_1 ; https://www.superkicks.in/products/puma-x-represent-deviate-nitro-elite-4-alpine-snow-puma-black ; https://www.vegnonveg.com/products/puma-x-represent-deviate-nitro-elite-4-alpine-snowpuma-black

## 4. Image, risks, left out
- Image: Nike's own product shot of the AJ11 Retro OG "Space Jam" pair, three-quarter front, from Nike's launch page
  https://www.nike.com/gb/launch/t/air-jordan-11-retro-og-space-jam-black-and-varsity-royal (image id 1ef86e86-...),
  rendered by Nike's CDN at native 2880x3600 on Nike's standard light-grey product underlay (the same treatment as the
  19 Dec AF1 cover). Local: `_work/2026-12-20-hourly-0756/desks/idlyhype/spacejam_pair_grey.jpg`, faces 0, sha256
  30f7f64e... Credit "Image: Nike". Framing: pipeline.framing ok (upscale 0.38); used focal [0.5085, 1.0], zoom 1.08,
  photo scale 0.405 (downscale only). No people, no watermark.
- Risks: exactly 12, no slack. Live prices/stock: if any pair goes out of listing or changes price at either store, the
  slide and caption are wrong (new G2 + G4). Cover says "Still List It". checkcopy shows a false-positive TN-baseline
  warning on "1996"; not a Tamil Nadu story.
- Left out: Space Jam 11 resale (no reseller lists the 2026 pair; Dawntown's ₹49,999 for the 2016 pair is single-sourced);
  Mainstreet's flat ₹28,699 AJ3 ask ("Ships In 28 Days", pre-order; company status unclear); adidas x SP5DER F50 (the two
  stores list different colourways); size counts.
- Hypebeast could not be read this session (every page returns an empty 202 challenge; not an auto-mode block). No
  auto-mode block hit. Myntra not touched.

## 5. Other candidates and why they lost
- B. Human Made (Nigo) at Superkicks: all 19 pieces listed 16 Dec are sold out (tees ₹11,499 to a ₹41,999 shirt). KILL: one
  seller is the only source, no brand image reachable (humanmade.jp 403), no keep.
- C. Complex's Best Sneakers of 2026 priced in India (Travis Scott x GTA VI AF1 resale from ₹29,999 at Crepdog Crew):
  KILL (9): list is 6 days old, slides into the price-gap angle, single resale source.
- Hypebeast/Complex 24 h leads (Corteiz x Nike Shox "Black Widow" 25 Dec, Kithmas, Palace Holiday, Dr. Doom Foamposite,
  50 Cent G6 holiday, Nike "Year of the Goat") had no Indian release.
