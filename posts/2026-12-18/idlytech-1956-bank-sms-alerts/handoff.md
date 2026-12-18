# @idlytech handoff, hourly 1956, Fri 18 Dec 2026: READY (13/14)

**Folder:** posts/2026-12-18/idlytech-1956-bank-sms-alerts/ (post.json, 01-04.jpg, render_report.json, caption.txt, alt.txt, self-score.json, reviewer-score.json, meta.json, handoff.md)

## 1. Story
Four banks drop SMS alerts for small electronic payments in January under RBI's revised rules (SMS mandatory only above ₹500 from 1 Jan 2027): HDFC 1 Jan (UPI ≤ ₹500), ICICI 7 Jan (all e-banking ≤ ₹500), Axis 15 Jan (all e-banking ≤ ₹500, notice dated 16 Dec), Canara 1 Jan (SMS only for debits > ₹200, credits > ₹500); email alerts continue for every amount. idly's worked example on slide 4: a ₹300 UPI payment after 15 Jan gets an SMS only from Canara.
- Cover headline: **Axis, HDFC, ICICI Stop SMS for Payments Up to ₹500 in January**
- Format: news carousel, 4 slides (cover + ₹500 RBI rule + 1-15 JAN dates + ₹300 worked example).
- Tag: **no tag** (Unsplash photo, not Axis's own image). idly.news article: **none** (`--no-idly-article`; caption has Sources:, no idly.news mention).

## 2. Gates
| gate | id | outcome | fixes |
|---|---|---|---|
| G1 | idlytech-G1-r1 | A BUILD (ceiling 13-14), B/C NO BUILD | name the banks incl. Axis on the cover; crop out the plots board with a phone number; per-bank dated slide; email step on a slide; RBI date only from 2 sources; no SBI/Kotak/IndusInd; one-word question. All applied. |
| G2G3 | idlytech-G2G3-r1 | PASS | optional label tweak (applied by replacing slide 4) |
| G2G3 | idlytech-G2G3-r2 | PASS | delta: slide 4 ₹300 worked example, slide 2 bullet 3, caption "idly's read" |
| G4 | idlytech-G4-r1 | PASS 13 | none |

Scores (hook read send keep reply original alone): desk 2 2 2 2 1 2 2 = 13 (re-scored after the r2 slide; first desk score was 12 with original 1) · reviewer 2 2 2 2 1 2 2 = 13 · **post (per-check min) 13/14**.

## 3. Facts main must re-check (2 URLs each)
1. RBI: instant SMS mandatory for e-banking transactions above ₹500; up to ₹500 bank's choice, no charge; email for all where email given (76D, 76E); issued 24 Jun 2026, in force 1 Jan 2027. https://rbi.org.in/Scripts/NotificationUser.aspx?Id=13543&Mode=0 · https://www.rbi.org.in/scripts/BS_PressReleaseDisplay.aspx?prid=63011 · (press) https://www.freepressjournal.in/business/hdfc-bank-to-stop-sms-alerts-for-upi-payments-up-to-500-new-rules-effective-from-january-1
2. HDFC: no SMS for UPI ≤ ₹500 from 1 Jan; UPI email continues; asked customers to keep email updated. https://www.businesstoday.in/personal-finance/banking/story/hdfc-bank-icici-bank-canara-bank-sms-alert-rules-to-change-from-january-2027-what-customers-need-to-know-572821-2026-12-14 · https://www.freepressjournal.in/business/hdfc-bank-to-stop-sms-alerts-for-upi-payments-up-to-500-new-rules-effective-from-january-1
3. ICICI: no SMS for e-banking ≤ ₹500 from 7 Jan; email continues. Business Today (above) · https://www.outlookmoney.com/banking/icici-bank-to-stop-sms-alerts-for-these-transactions-from-january-7
4. Axis: no SMS for e-banking ≤ ₹500 from 15 Jan; email continues. https://www.creditkeeda.com/news/axis-sms-alerts-500-discontinued-january-2027 · https://www.thehansindia.com/tech/all-banks-to-stop-sms-alerts-for-upi-payments-under-rs-500-from-january-2027-1152539 (Zee Business headline confirms "Axis Bank joins", body paywalled)
5. Canara: from 1 Jan SMS only for debits > ₹200 and credits > ₹500; email continues. Business Today (above) · https://www.gizbot.com/news/hdfc-icici-canara-bank-stop-sms-alerts-upi-payments-rs-500-january-2027-130341.html

## 4. Image, risks, left out
- Image: Unsplash, Zoshua Colah, "Axis Bank ATM, near HDFC Bank ATM, Kamshet, Pune" (Unsplash License), https://unsplash.com/photos/a-bank-building-with-a-sign-on-the-front-of-it-Na-l8iK1oiE, 3000x2000, dl.py faces 0; framing ok (zoom 1.0, upscale 0.68), focal moved to [0.455, 0.5] to keep the whole Axis logo and crop out a private plots-for-sale board with a phone number. Credit: "Photo: Zoshua Colah / Unsplash" (card + last caption line). Details in meta.json.
- Risks: no bank's own notice page was reachable (bank terms rest on press reports of customer notices; RBI's text read directly). Axis's 15 Jan date rests on CreditKeeda + The Hans India (smaller outlets). A bank could change its date before 1 Jan. Not fresh today: newest notice is Axis (16 Dec); HDFC's has been reported since 29 Nov.
- Left out: ICICI's FASTag SMS exception (one source only); Airtel Payments Bank (Digit + Hans India, kept off to keep "four banks" clean); SBI, Kotak, IndusInd (named in roundups without dates or terms); RBI's new fraud compensation scheme; no fraud-risk maths.
- Overlap: personal-finance story; check @idlynews isn't running the same today.

## 5. Other candidates (for the report)
- B Meta blocks rival general-purpose AI assistants on the WhatsApp Business API; Vaishnaw: Centre will "call Meta" (Inc42 18 Dec): NO BUILD at G1 (~9: no date, policy-watcher send 1, representative WhatsApp-icon image).
- C Bima Sugam beta live with motor insurance from 12 insurers (MediaNama 17 Dec): NO BUILD (~10: one source, new vehicles only, no real image, overlaps @idlyautomotive).
- Dropped before G1: WhatsApp starts SIM binding rollout (same story as this morning); Atomberg listing +31%, closed 40%+ up (follow-up of 16 Dec, send 1); Google's 3-page limit for signed-out desktop search (global); iQOO 16s 7 Jan at ₹60-70k (narrow, price range only); Truecaller-TaskGenie, CRED FY26, Blume fund (trade news); NPCI MyUPI on 12 apps without GPay (16 Dec, one primary source); December phone price hikes (two weeks old, price-up); Tech Gifts by Budget (Christmas special, 0 of 4 still unused: 2 sources per price too slow for the peak).
- Tooling note: Wikimedia Commons API and upload.wikimedia.org returned 429 all evening; the Unsplash internal search API was blocked by the auto-mode classifier, so the image was found by web search and downloaded from images.unsplash.com through dl.py.
