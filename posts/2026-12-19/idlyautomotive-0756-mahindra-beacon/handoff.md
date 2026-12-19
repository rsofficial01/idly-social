READY (desk 12/14)

# @idlyautomotive, 07:56 peak run (Sat 19 Dec 2026)

Folder: `posts/2026-12-19/idlyautomotive-0756-mahindra-beacon/` (post.json, 01-04.jpg, render_report.json, caption.txt,
alt.txt, meta.json, reviewer-score.json, handoff.md). Self-score is in `_work/2026-12-19-hourly-0756/selfscores/idlyautomotive.json`.

## 1. Story
- **Story:** Mahindra has named its production BE.07 "Beacon" (announced 18 Dec 2026). It is a flagship electric SUV, over 4.7 m
  long, with seven seats, on the INGLO platform. Mahindra's own page sets the full reveal for 11 January 2027, in Udaipur.
  Launch date, price, battery and range are not announced. Mahindra's 15 Aug 2022 EV plan listed BE.07's launch as October 2026.
- **Cover:** "Planned for October 2026, Mahindra's Seven-Seat EV Beacon Is Revealed 11 January" (3 lines, 72 px).
- **Format:** news carousel, 4 slides.
  - 02: 11 JAN 2027, the full reveal in Udaipur, with size, seats and platform.
  - 03: OCT 2026, BE.07's launch date in Mahindra's August 2022 plan, and idly's 53 months from concept to reveal.
  - 04: 2ND, Beacon as Mahindra's second seven-seat EV after the XEV 9S (27 Nov 2025, ₹19.95 lakh intro); Beacon's launch date,
    price and range not announced.
- **Tag:** @mahindraelectricsuvs, linked from Mahindra Electric's own site (mahindraelectricsuv.com header/footer and the Beacon
  page). The reviewer confirmed it at G1.
- **idly article:** none. No idly.news article on the Beacon (API checked 08:05 IST). story_id is null, the caption has a
  Sources line, and checkcopy ran without `--idly-article`.

## 2. Gates
| id | outcome | fixes |
|---|---|---|
| G1-r1 | PASS: build 1 (Beacon), ceiling 13 | cover to lead with the stake, no "promised/late/delayed"; 2022 plan neutral on a slide; 2 sources for Udaipur; no guessed price/battery/range; crop clear of Mahindra's lettering; reply about the family's next seven-seater |
| G2G3-r1 | PASS | none (asked to watch logo legibility and 1.41x softness at G4) |
| G4-r1 | FIX, 11 (hook 1) | name-and-date cover = hook 1; cover changed to lead with the 2022 plan (reviewer's wording) |
| G4-r2 | **PASS 12** | none |

Two copy edits came after the G2G3 PASS and before G4-r1. Both were declared to the reviewer.
- Slide 3, bullet 1: "BE.07 (now Beacon) shown 15 Aug 2022".
- Slide 4: the label now names Beacon; "fourth born-electric" moved to the caption.

Scores (hook, read, send, keep, reply, original, alone):
- Desk: 2 2 1 2 1 2 2 = 12
- Reviewer: 2 2 1 2 1 2 2 = 12
- **Post (per-check minimum): 12.** It is at the floor, so any copy change needs a new G4.

## 3. Facts main must re-check (2 URLs each)
- **Name Beacon, codename BE.07, over 4.7 m, seven seats, INGLO (18 Dec):**
  - https://www.autocarindia.com/car-news/mahindra-beacon-name-revealed-for-production-spec-be-07-suv-441625
  - https://www.motorbeam.com/mahindra-beacon-electric-suv-to-be-unveiled-on-11-january-2027/
- **Full reveal 11 January 2027:**
  - https://www.mahindraelectricsuv.com/esuv/beacon.html (title "Full Reveal on 11 Jan 2027")
  - https://www.autocarindia.com/car-news/mahindra-beacon-name-revealed-for-production-spec-be-07-suv-441625
- **Udaipur:**
  - https://www.motorbeam.com/mahindra-beacon-electric-suv-to-be-unveiled-on-11-january-2027/
  - https://www.cardekho.com/news/general/mahindra-be07-gets-a-new-name-meet-the-beacon-unveiling-on-january-11-37144.htm
- **INGLO is also under BE 6, XEV 9e and XEV 9S:**
  - https://www.rushlane.com/new-mahindra-beacon-electric-suv-teased-premium-flagship-over-4-7m-launch-11-jan-2027-12563647.html
  - the CarDekho link above
- **Fourth born-electric SUV (caption):** Autocar (above) ("fourth born electric model"); Rushlane (above).
- **Launch date, price, battery and range not announced:** MotorBeam and CarDekho (above). Autocar's ₹20-30 lakh is a guess and
  is left out.
- **BE.07 shown 15 Aug 2022; the 2022 plan listed its launch as "October 2026":**
  - https://www.mahindra.com/news-room/press-release/en/mahindra-unveils-five-electrifying-suvs-under-two-brands-based-on-the-purpose-built-inglo-platform
  - https://www.autocarindia.com/car-news/next-mahindra-ev-launch-confirmed-for-439099 (26 Feb 2026: "originally promised launch
    timeline of October 2026")
- **About 53 months:** idly's maths. 15 Aug 2022 to 11 Jan 2027 is 52 months and 27 days.
- **XEV 9S launched 27 Nov 2025 at ₹19.95 lakh intro, ex-showroom:**
  - https://www.mahindra.com/news-room/press-release/en/mahindra-unveils-xev-9s-indias-big-new-electric-7-seater-suv-starting-at-rupees-19.95-lakh
  - https://www.autocarindia.com/car-news/mahindra-xev-9s-launched-at-rs-1995-lakh-438516
- **Beacon is Mahindra's second seven-seat EV (XEV 9S the first):**
  - Autocar 18 Dec: "the XEV 9S, the only other Mahindra SUV with 7 seats"
  - https://www.indiatvnews.com/auto/mahindra-xev-9s-electric-suv-launched-in-india-at-rs-19-95-lakh-first-7-seater-ev-from-the-brand-2025-11-27-1019256

## 4. Image, risks, left out
- **Image:** Mahindra's official Beacon teaser, the actual car's rear corner and red tail-lamp.
  - Page: https://www.mahindraelectricsuv.com/esuv/beacon.html (banner on mahindraelectricsuv.com)
  - Source file: 1921x960, downloaded with dl.py, faces 0, sha256 8e96e486...
  - Crop: a plain crop (x 330-1200) removes Mahindra's own "BEACON / Arriving 11 January 2027" lettering. Nothing is added or
    composited.
  - Framing: pipeline.framing gave focal [0.5,0.5], zoom 1.0, 1.41x upscale (inside the 2x limit), full-bleed. No box or blur.
  - Credit: "Image: Mahindra". Licence: Mahindra official promotional image, used credited for news. 0 people, no watermark.
- **Risks:**
  - The photo is an abstract close-up, which is why the hook needs the 2022 line.
  - send is 1: there is no price or range yet.
  - The post is at the 12 floor.
  - If Mahindra changes the reveal date or venue before posting, re-check slide 2.
- **Left out:** every expected price, battery, range and AWD figure (outlets' guesses), spy-shot features, and Rushlane's
  "launch 11 Jan" wording (Mahindra's page says "Full Reveal"; no launch date is given).

## 5. Other candidates and why they lost
- **Brezza beat Nexon by 48 units in November's compact-SUV table** (Rushlane 18 Dec): G1 ceiling 12. The model numbers have
  been out since early December, keep is 1, and it is close to the first-week "Last Month's Bestsellers" special.
- **Royal Enfield Hunter 350 (23,188) outsold the Bullet 350 (22,420) in November:** killed at G1. Only Rushlane has the
  model-wise numbers.
- **Christmas "Year-End Offers This December" (0 of 4 used):** not built. This is a peak run, so news wins ties. Makers' pages mostly
  say "up to", with city and dealer variation, so 2-source, checked-today confirmation of each offer was not realistic by 09:20.
- **Draft rule, ABS on L2 two-wheelers from 1 Apr 2028 plus two BIS helmets:** the draft is dated 4-8 Dec, outside the 24-48 h
  window.
- **idly.news auto items (Rimac Nevera ends at 71 cars, V12 classic Range Rover, Hyundai N GT race car):** foreign, with a low
  Indian stake.
