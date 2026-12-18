# @idlyautomotive, 19:56 peak run: BUILT at 12 (built at main's request; this replaces the earlier SKIP)

Folder: `posts/2026-12-18/idlyautomotive-1956-mercedes-fta-cuts/` (post.json, 01-04.jpg, render_report.json, caption.txt, alt.txt, self-score.json, reviewer-score.json, meta.json, handoff.md)

## 1. Story
- **Story:** Mercedes-Benz India cut 9 imported models by ₹7.5 lakh to ₹65 lakh (announced 18 Dec). The company cites the India-EU FTA's expected benefits and the rupee's 30-day rise. Its India-made models get no cut and cost up to 2.5% more from 1 January 2027.
- **Cover:** "After the EU Deal, Mercedes Cuts ₹40 Lakh Off the G 63. India-Made Mercs Rise in Jan" (3 lines; checkcopy warns 17 words, no errors).
- **Format:** news carousel, 4 slides.
  - 02: ₹40 lakh off the G 63.
  - 03: idly's per cent cuts, from 14.8% (SL 680) down to 5.8%.
  - 04: India-made models get no FTA cut and cost up to 2.5% more in January.
- **Tag:** no tag. mercedes-benz.co.in returns 403 to curl and WebFetch, so the handle couldn't be confirmed on a Mercedes-owned page.
- **idly article:** 4003 matches the story but doesn't carry the January 2.5% rise. So the caption uses a Sources line and checkcopy ran without `--idly-article`.

## 2. Gates
| id | outcome | fixes |
|---|---|---|
| G1-r1 | A: BUILD at the floor (ceiling 12, send 1) | carried every fix |
| G1-r2 | send-2 re-angle: still send 1 | desk skipped; main overruled (the 12 gate decides) |
| G2G3-r1 | FIX | cover made Mercedes the actor, "after" the deal, rise "in Jan"; slide 4 EV line reworded to "no change" |
| G2G3-r2 | PASS | - |
| G4-r1 | FIX, 11 (read 1) | slide 4 label repeated the stat; now "India-Made Mercs: No FTA Cut, Dearer in January" |
| G4-r2 | **PASS 12** | - |

Scores (hook, read, send, keep, reply, original, alone):
- Desk: 2 2 1 2 1 2 2 = 12
- Reviewer: 2 2 1 2 1 2 2 = 12
- **Post (per-check minimum): 12.** It is at the floor, so any copy change needs a new G4.

## 3. Facts main must re-check
- **All 9 old and new ex-showroom prices.** G 63 and G 63 Offroad Pro ₹3.80 cr to ₹3.40 cr; SL 680 Monogram ₹4.40 cr to ₹3.75 cr; GT 63 Pro ₹3.65 cr to ₹3.25 cr; CLE 300 Cabriolet ₹1.16 cr to ₹1.04 cr; A45 ₹87.5 lakh to ₹80 lakh; S 680 ₹3.45 cr to ₹3.25 cr.
  - https://www.autocarindia.com/car-news/mercedes-benz-reveals-post-india-eu-fta-car-prices-441621
  - https://www.autox.com/news/industry-news/mercedes-benz-india-cuts-prices-by-up-to-rs-65-lakh-on-imported-models-after-india-eu-fta-125277/
  - Also GaadiWaadi: https://gaadiwaadi.com/mercedes-benz-cars-to-get-cheaper-by-up-to-rs-65-lakh-heres-why/
- **Reasons (FTA benefits plus the rupee) and "could rise again if the rupee falls":** Autocar India and autoX (above), and https://www.motorbeam.com/mercedes-benz-cars-get-cheaper-in-india-by-up-to-rs-65-lakh-following-india-eu-fta/
- **India-made models up to 2.5% dearer "from 1 January 2027":** MotorBeam, autoX and GaadiWaadi. Autocar India says only "from January 2027".
- **GLA, C-Class, GLC and E-Class are made in India:** autoX and GaadiWaadi.
- **Imported EVs and plug-in hybrids unchanged:** Autocar India, autoX and MotorBeam.
- **idly's maths:** 40/380 = 10.5%, 65/440 = 14.8%, 40/365 = 11.0%, 12/116 = 10.3%, 7.5/87.5 = 8.6%, 20/345 = 5.8%.

## 4. Image and risks
- **Image:** Mercedes-Benz Media (Mercedes-Benz AG's own press site), press kit "The GELÄNDEWAGEN" (26 Mar 2024), https://media.mercedes-benz.com/press-kit/eb339427-63e4-4cf9-b730-2b0444f9535e
  - File 24C0079_006.jpg: a Mercedes-AMG G63 in MANUFAKTUR dark olive, 3307x4961, © Mercedes-Benz AG.
  - dl.py found 0 faces. A German press plate is visible.
  - Credit "Image: Mercedes-Benz". sha256 and the signed URL are in meta.json.
  - Framing: framing.py said ok. I set the cover to focal [0.548, 0.516], zoom 1.15 (a 0.376 downscale).
  - The blue G 63 shot was refused by dl.py because a face was detected.
- **Risks:**
  - Prices are ex-showroom and could move with the rupee (the company says so).
  - "1 January" rests on 3 outlets, not Mercedes's own release, which I couldn't reach.
  - The FTA's duty cuts aren't in force yet. The cover says "after", not "because of".
- **Deliberately left out:**
  - The "90% made in India" share.
  - The January 2026 "no price cuts" quote.
  - Skoda, VW and BMW pricing.
  - The EQS SUV (sources disagree on whether it is made in India).
  - MotorBeam-only "effective 18 Dec".

## 5. Other candidates (dropped)
- **B. Maruti x BPCL service points:** no count, date or service list; the only image is an MoU photo with people.
- **C. Mahindra Beacon:** name only, no price, dark teaser.
- **Dropped before G1:** TVS Moto2 (10 Dec); Harley X350T (12 or 13 Jan, no price); top 10 scooters; RE breakdown; Honda QC3; Skoda/Tata January rises; Year-End Offers; Audi FTA models; Denza Z; Delhi curbs (GRAP Stage I only).
- **Notes:**
  - Commons returned HTTP 429 all evening.
  - The Mercedes media API works without login (api.media.mercedes-benz.com/en/jsonapi/presskits/<id>?include=images, then images/<id>?include=image for the original URL). Useful for future Mercedes stories.
