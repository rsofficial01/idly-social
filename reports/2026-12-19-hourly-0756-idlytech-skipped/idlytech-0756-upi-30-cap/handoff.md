SKIP (best 13/14: no usable full-bleed photo of the actual subject; G3 photo FIX unmet after a second, time-boxed search to 08:57)

# @idlytech hourly 0756 handoff, Sat 19 Dec 2026

## 1. Story
- Story: NPCI's 30% UPI market-share cap for third-party apps is due 31 Dec 2026. In November PhonePe handled 11.1 bn of
  24.72 bn UPI payments (44.9%) and Google Pay 7.76 bn (31.4%); NPCI is reported likely to extend a third time, nothing announced.
- Cover headline (G2 PASS): "PhonePe Handles 45% of UPI. NPCI's 30% Cap Is Due 31 December"
- Format: news carousel (cover + 3 detail slides: 44.9% share; idly's arithmetic "12 crore" payments a day over the cap at
  November's volume; 31 DEC deadline, extension reports, what changes for users). Tag: none. idly.news article: none (story_id null).
- Copy is finished and checkcopy-clean in this folder (post.json, caption.txt, alt.txt, meta.json); NOT rendered.

## 2. Gates
| id | outcome | fixes |
|---|---|---|
| idlytech-G1-r1 | PASS: build A (UPI cap). Predicted ceiling A 14; B 11 (kill); C 10 (kill) | one base for shares; label arithmetic "At November's Volume"; extension stated honestly; 2 sources for "new sign-ups restricted, existing users keep paying"; image rules |
| idlytech-G2G3-r1 | FIX (picture only; words PASS, facts and sums checked) | replace photo: Unsplash PhonePe-QR shop photo puts the idly logo over bright cooler glass, and a sharp, scannable stranger's payment QR sits under the headline |
| G4 | not reached | |

## 3. Facts main must re-check (if this is revived), 2 URLs each
- Nov 2026: total 24.72 bn UPI payments; PhonePe 11.1 bn; Google Pay 7.76 bn; Paytm 1.94 bn; Navi 1.36 bn
  https://entrackr.com/news/phonepe-retains-lead-with-111-bn-upi-transactions-in-nov-g-pay-records-776-bn-12918440
  https://inc42.com/buzz/navi-gains-upi-market-share-in-november-google-pay-and-paytm-slip/
- Cap: no third-party UPI app above 30% of volume, rolling three months, introduced Nov 2020
  https://www.medianama.com/2026/12/223-npci-may-extend-upi-market-share-cap-deadline/
  https://bfsi.eletsonline.com/npci-upi-market-share-cap-deadline/
- Deadline moved in 2022 (to 31 Dec 2024) and Dec 2024 (to 31 Dec 2026)
  https://www.businesstoday.in/tech-today/news/story/npci-extends-30-upi-market-share-cap-deadline-on-3rd-party-apps-to-december-2026-459171-2024-12-31
  https://www.medianama.com/2025/01/223-npci-extends-upi-market-share-cap-deadline-to-2026-google-phonepe-relief/
- Likely third extension, shorter than two years; no NPCI decision (none found on the morning of 19 Dec)
  https://inc42.com/buzz/npci-likely-to-defer-upi-market-cap-deadline-amid-mdr-uncertainty-report/
  https://freepressjournal.in/business/npci-likely-to-extend-30-upi-market-share-cap-deadline-again
- If enforced: app over 30% restricts new onboarding; existing users keep paying
  https://www.medianama.com/2026/12/223-npci-may-extend-upi-market-share-cap-deadline/
  https://bfsi.eletsonline.com/npci-upi-market-share-cap-deadline/
- idly's sums: 30% x 24.72 = 7.416 bn; PhonePe 3.684 bn over (/30 = 12.3 crore a day); Google Pay 0.344 bn over (1.1 crore a day).

## 4. Image: why it failed (faces 0 on everything kept)
- Unsplash, Adhitya Sibikumar, "Pepsi cooler with drinks and payment qr code" (3000x2000, Unsplash License): a real PhonePe QR
  standee and sticker at an Indian shop. G3 FIX: logo zone lands on bright cooler glass, and the big sticker QR (a real
  shopkeeper's scannable payment QR) sits under the headline. No 4:5 crop clears both (sticker sits right under the standee,
  overlapping it horizontally), and the standee's own QR is frontal enough to scan.
- PhonePe's own images: press-release images are 456-912 px (SmartPOD render 912x594 needs a 2.27x upscale, over the 2x limit);
  the SmartSpeaker product-page render (1600x1762, phonepe.com business page) has the device in the bottom 47-83% of the frame,
  so no full-bleed crop keeps it clear of the headline block; other product-page images are graphics or have faces (dl.py refused).
- Google Pay pages/blog: images too small (502-752 px), unrelated (Flex credit-card promo), or with faces.
- Commons: no PhonePe/Google Pay/UPI shop photo; "Local Sweet Shop - North 24 Parganas" (QR codes in India) and an Unsplash
  kirana store and street-vendor cart were refused by dl.py for faces; Commons API and search returned 429/"too busy" repeatedly.
- Second round (main's leads, 08:44-08:57):
  (1) phone screens with the PhonePe/Google Pay/UPI app: Unsplash has none ("phonepe app", "upi app", "google pay india" = 0 results;
  "google pay app" = Google search/Chrome/3D logo renders; the one UPI-tagged phone photo is a man's portrait). Commons has none.
  PhonePe's press-release app screenshot (Credit Score Pro, 1080x2400) is a UI graphic selling a ₹99/month product: rejected.
  (2) PhonePe or NPCI office/signage: no Commons/Unsplash photo exists (PhonePe's Wikipedia page carries only its logo; NPCI's
  Commons category is logos plus an 800x400 UPI.jpg). PhonePe's merchant-page photos (5 slider images, 1920 px) all have faces.
  (3) SmartSpeaker render: pipeline.framing returns focal [0.5,0.5] zoom 1.0, but the device sits at y 620-1130 of 1350 with its QR
  under the headline; no crop moves it above y 742 (device bottom is at 83% of the source).
  Also tried Commons "Bhim upi ID to accept entrance fee at Shaurya Smarak Bhopal" (CC BY-SA 4.0, faces 0, got through after
  repeated 429s): a huge frontal, scannable QR fills the whole headline block in any crop that shows the sign's "BHIM / UPI
  Accepted Here" header, and it's an Indian Bank sign, not PhonePe or Google Pay. Same failure as G3, so not sent.
- Not used: any generic stand-in (banknotes, generic QR phones, logo renders), per the brief.
- NPCI re-check 08:50: still no announced extension (news search); the cover would stand if a photo turns up.

## 5. Other candidates and why they lost
- B. Telangana HC and the Jangaon Collector's alleged AI-drafted land orders: G1 ceiling 11 (no keep, narrow send). Killed.
- C. ChatGPT live video (GPT-Live-1.2) for Plus/Pro, "Quip" voice for Free/Go: G1 ceiling 10 (India prices unconfirmed, no image of
  the feature). Killed.
- Also scanned: Semicon 2.0 design guidelines (19 Dec; numbers already notified in Aug), Meta/WhatsApp AI-assistant curbs and
  Vaishnaw (single source), iQOO 16s 7 Jan launch (price only "expected"), Vivo V80 FE ₹52,999 (sale date disputed 23 vs 24 Dec),
  CRED FY26, Truecaller-TaskGenie, Google 3-page search limit. Christmas "Tech Gifts by Budget" not attempted (peak run, news wins;
  no prices double-confirmed today). No "price went up" story used.
- Revival note: the UPI story stays live until NPCI decides (deadline 31 Dec). With a clean photo (e.g. a high-res PhonePe press
  image of the SmartSpeaker/standee, or a shop photo with no scannable QR), it can go straight to G3 with the copy in this folder;
  re-check NPCI for an extension first, since that changes the cover.
