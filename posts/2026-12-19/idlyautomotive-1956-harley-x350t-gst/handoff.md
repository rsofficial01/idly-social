READY (reviewer G4 round 3: PASS 14/14; post score = per-check minimum of desk and reviewer = 13/14, send 2 on both)

# @idlyautomotive, 19:56 peak run (Sat 19 Dec 2026)

Folder: `posts/2026-12-19/idlyautomotive-1956-harley-x350t-gst/`
Files: post.json, 01-04.jpg, render_report.json, caption.txt, alt.txt, meta.json, handoff.md.

## 1. Story
- **Story:** Harley-Davidson's X350T is a 350cc sibling of the X440 T, built by Hero MotoCorp and shown at EICMA (Milan) in
  November. Autocar India and Autocar Professional report a launch in the first half of January 2027, with media first rides on
  12 January. Its 350cc engine puts it in the 18% GST slab. The 440cc X440 and X440 T pay 40%, the rate since 22 Sep 2025.
  The price isn't announced; the bike is expected to sit below the X440 (from Rs 2.35 lakh).
- **Cover:** "Harley's 350cc X350T Lands by Mid-January in the Classic 350's 18% GST Slab, Not 40%" (3 lines, 72 px).
- **Format:** news carousel, 4 slides.
  - 02: 16%, idly's maths. At the same pre-tax price, 18% GST gives a sticker about 16% lower than 40%
    (Rs 1.18 lakh vs Rs 1.40 lakh per Rs 1 lakh; 1.18/1.40 = 0.84).
  - 03: about Rs 46,000, what an X440 costs over a Classic 350 (idly's maths). Starting ex-showroom prices, checked 19 Dec:
    Classic 350 Rs 1.89 lakh, CB350 Rs 1.95 lakh, X440 Rs 2.35 lakh.
  - 04: 12 Jan, the media first ride; launch by mid-January. Price not announced; expected below the X440's Rs 2.35 lakh.
    Classic 350 and CB350 are in the 18% slab too.
- **Tag:** none. The cover is a Wikimedia Commons photo by user 802xr (CC BY 4.0), not a brand image, so there's no image owner
  to tag. The reviewer agreed at G1. (Harley-Davidson India's own site links instagram.com/harleydavidson_india, but that account
  doesn't own this photo, so it is not tagged.)
- **idly article:** none. There is no idly.news article on the X350T (API checked 20:00 IST). story_id is null, the caption has
  a Sources line, and checkcopy ran without `--idly-article`.

## 2. Gates
| id | outcome | fixes |
|---|---|---|
| G1 (201227) | BUILD cand. 1 (ceiling 12-13); KILL 2, 3 | state the fact, not Harley's intent; drop the "X440 re-taxed = Rs 1.98 lakh" line; no launch date, no hp/Nm, no price guesses; only prices that 2 sources agree on; rivals need 2 sources |
| G23 (202412) | words PASS; picture FIX | look for an official image (none reachable: heromotocorp.com returns 403 to everything, H-D India has no X350T page); else re-frame the Commons photo with fewer visitor torsos -> new crop x 560-1259 |
| G4 r1 (202705) | FIX, 11 (send 1, keep 1) | add a price-ladder slide (Classic 350, CB350, X440, checked today) and the rival prices in the caption; reply question changed |
| G4 r2 (203049) | PASS 13 (send 1) | none required. I ran r3 because of the page's "send 2 or skip" test |
| G4 r3 (203252) | **PASS 14** | cover now speaks to the Classic 350 buyer; slide 4 gives the sourced ceiling "expected below X440's Rs 2.35 lakh" |

The reviewer calls send 2 "borderline, the weakest 2 on the card" because there's no X350T price.

## 3. Facts main must re-check (2+ URLs each; full list in meta.json)
- **First half of January 2027 launch; media first rides 12 Jan; 350cc air-oil-cooled engine in the 18% bracket; expected below
  the X440:**
  - https://www.autocarindia.com/bike-news/harley-davidson-x350-t-to-be-launched-in-the-first-half-of-january-2027-441622
  - https://www.autocarpro.in/news/harley-davidson-x350-t-to-launch-in-january-2027-136683
  - Rushlane (12 Jan in the body, 13 Jan in the headline, so no launch date is printed):
    https://www.rushlane.com/harley-x350t-launch-13th-jan-2027-new-350cc-engine-12563604.html
- **GST up to 350cc 18%, above 350cc 40%, from 22 Sep 2025:**
  - https://upstox.com/news/business-news/tax/gst-impact-on-motorcycle-honda-shine-splendor-classic-350-in-18-gst-slab-himalayan-450-ktm-390-to-cost-more/article-180692/
  - https://www.autocarindia.com/auto-features/prices-of-motorcycles-above-350cc-calculated-with-revised-gst-rates-437033
  - Upstox also says the Classic 350 and the H'ness CB350/CB350 RS stay at 18%.
- **Classic 350 from Rs 1,88,934, ex-showroom Chennai (Redditch Red):**
  - https://www.royalenfield.com/in/en/motorcycles/classic-350/ (checked 19 Dec)
  - Autocar Pro, 6 Oct 2026: Rs 1.89 lakh
- **CB350 from Rs 1,95,200:**
  - https://www.bikedekho.com/honda/cb350 (checked 19 Dec)
  - https://www.autocarpro.in/news/honda-announces-pricing-for-qc3-e-scooter-cb500-and-updated-cb350-range-134847
  - BikeWale's average shows Rs 1,95,619.
- **X440 from Rs 2.35 lakh:**
  - https://www.bikewale.com/harleydavidson-bikes/x440/ (Vivid Rs 2,35,000, checked 19 Dec)
  - Autocar India, 18 Dec
- **Rivals Classic 350 and CB350:**
  - Autocar India (above)
  - https://www.bikedekho.com/news/breaking-upcoming-harley-davidson-x350t-showcased-at-ibw-2026-20768
- **EICMA reveal by Hero:**
  - https://www.autocarpro.in/news/hero-motocorp-unveils-flagship-xpulse-450-and-harley-davidson-x350t-at-eicma-2026-135697
  - evo India
- **16% and Rs 46,000 (46,066):** idly's maths, labelled on the slides.

## 4. Image, risks, left out
- **Image:** the actual X350T at EICMA 2026.
  - Commons page: https://commons.wikimedia.org/wiki/File:Harley-Davidson_X350T.jpg
  - Author 802xr, own work, CC BY 4.0.
  - The 1280px thumbnail was used. The 1416x967 original was refused with HTTP 429 from 20:11 to 20:25 IST; Wikimedia asks for
    standard thumbnail sizes.
  - dl.py found 0 faces. Crop: a plain crop, x 560-1259, nothing added. pipeline.framing gave focal [0.5,0.5], zoom 1.0,
    upscale 1.55x.
  - Credit: "Photo: 802xr / Wikimedia Commons, CC BY 4.0" (cover and last line of the caption).
- **Double-check before publishing:**
  1. The cover is a show-floor phone shot at 1.55x. Headless visitor torsos sit at the top corners; no faces.
     - The reviewer passed it but suggests re-framing from the 1416px original if it downloads before publishing.
     - A re-frame changes the cover, so it would need a fresh G4.
  2. Re-check that the X350T price or launch date hasn't been announced since 20:35 IST. If Harley announces a price, slides 03-04
     and the caption need updating.
  3. Prices on slide 03 are ex-showroom starting prices on different city bases (Classic: Chennai; CB350/X440: listed averages).
     The gap is labelled "roughly".
  4. Same-day topic check: nothing else on @idlyautomotive today is about Harley or two-wheeler GST (this morning: Beacon).
- **Left out:**
  - Expected power and torque (22 hp / 30 Nm)
  - All outlet price guesses (Rs 1.99, 2.0 and 2.20 lakh)
  - The X440 T price (2.86 vs 2.84 conflict)
  - The exact launch date (12 vs 13 Jan)

## 5. Candidates
1. **Harley-Davidson X350T in the 18% GST slab:** BUILT, final PASS 14 at G4.
2. **ABS on every two-wheeler from April 2028, which Kotak says could raise prices up to 10%:** KILLED at G1. The draft is from
   early December; only the analyst note (16-17 Dec) is new; the image would be a stand-in commuter bike; road safety already ran
   on 17 Dec.
3. **Christmas special, "Year-End Offers This December" (auto 0 of 4 used):** KILLED at G1. Candidate 1 is the stronger news
   story for a peak run, discount posts got 0, and "up to" or dealer-varying terms can't be confirmed in 2 sources and checked
   today in time.
