READY posts/2026-12-25/idlytech-0756-whatsapp-arattai-proposal | tags none | christmas_special no | G4 packet 082159-idlytech-G4

# @idlytech: Govt Proposes Letting WhatsApp Users Message Apps Like Arattai

## Story
On Thursday, 24 December, MeitY released a consultation paper on the online safety of citizens. It proposes that messaging
services be interoperable. IT minister Ashwini Vaishnaw said this should happen "as far as technologically possible", and
gave the example of sending a message from WhatsApp to an Indian app such as Zoho's Arattai. The paper also proposes an
opt-out from algorithm-driven feeds, labels on AI content, an end to tracking children for targeted ads, VPN services
registering and assisting law enforcement, and complaints that go from the platform to a state body and then to a national
body. These are proposals, not rules: whether a new law is needed will be decided after the consultation. Comments are open
until 31 January 2027 (onlinesafety[at]gov[dot]in or MyGov).
idly's angle: WhatsApp already does this in Europe under the EU's Digital Markets Act. One-to-one chats with other apps
started in November 2025, and group chats (with Balsio) from 4 December 2026. idly's maths turns the minister's NCRB figure
(66 lakh+ complaints in five years) into over 3,600 complaints a day.
No idly.news article (meta idly_article false, story_id null; the caption has a Sources line). Format news, 4 slides.

## Slides
1. Cover: "Govt Proposes Letting WhatsApp Users Message Apps Like Arattai". Photo: a hand holds a phone showing WhatsApp's start screen. Credit: Photo: Mika Baumeister / Unsplash, Unsplash License
2. 24 DEC · What MeitY's Online Safety Paper Proposes: interoperable where technically possible; opt-out from algorithm feeds, AI labels; no ad tracking of children, VPN services to register (Sources: PIB, The Hindu, BusinessLine, Business Standard)
3. NOV 2025 · WhatsApp Already Messages Other Apps in Europe: one-to-one from Nov 2025; groups from 4 Dec 2026 with Balsio; opt-in, required by the EU's DMA (idly's comparison. Sources: Meta, MacRumors, TechCrunch)
4. 31 JAN · Last Day to Comment on the Proposals: email onlinesafety@gov.in or MyGov; Govt's case: 66 lakh+ fraud complaints in five years; idly's maths: over 3,600 complaints a day (idly's maths. Sources: PIB, Inc42, The Hindu)

## Gates
| packet | verdict | fixes |
|---|---|---|
| 080830-idlytech-G1 | BUILD B (MeitY paper); KILL A (₹10,000 phones vanishing, Counterpoint: keep 1 for a forecast, stand-in phone cover, Business Today already ran the 47%→1% framing, third phone-price post in 6 days); KILL C (UPI 0.4% MDR deferral: no new milestone, keep 1, no cover) | Followed the conditions: "Proposes" in the headline, Arattai example credited to Vaishnaw, same-period check on 66 lakh / ₹55,000 crore (PIB: both "in the last five years"), comment route copied from PIB, no URL or email in the caption, neutral tone |
| 081948-idlytech-G2G3 | PASS words + picture | First packet refused by gate.py because a TechCrunch URL's date path looked like a score; I removed the URL and resubmitted. Before G2G3 I switched the photo: the first pick (Amin Moshrefi's WhatsApp icon close-up) had been this page's cover on 18 Dec |
| 082159-idlytech-G4 | PASS 12 (hook 2, read 2, send 1, keep 2, reply 1, original 2, alone 2) | Took the optional G2G3 note: slide 4 bullet "Govt's case: 66 lakh+ fraud complaints in five years" |

Per-check minimum with the desk's score (kept in the run's selfscores folder) is at the gate: hook 2, read 2, send 1, keep 2, reply 1, original 2, alone 2, total 12.

## Facts and sources
1. Paper released 24 Dec. Comments until 31 Jan 2027, "by mail to onlinesafety[at]gov[dot]in or through the MyGov platform":
   PIB (English, PRID 2354876, 24 Dec 18:16) https://pib.gov.in/PressReleaseIframePage.aspx?PRID=2354876 (MyGov link: https://innovateindia.mygov.in/online-safety/) ;
   The Hindu https://www.thehindu.com/sci-tech/technology/it-ministry-publishes-online-safety-consultation-paper-mooting-vpn-registration-whatsapp-interoperability/article71853571.ece ;
   Business Standard https://www.business-standard.com/technology/tech-news/govt-proposes-criminal-action-against-users-involved-in-online-abuse-126122401050_1.html
2. Interoperability, "as far as technologically possible", WhatsApp to Arattai/Zoho example (Vaishnaw): PIB ; The Hindu ;
   India Today https://www.indiatoday.in/technology/news/story/government-plans-whatsapp-arattai-interoperability-ai-labels-algorithm-opt-out-3068330-2026-12-24 ;
   Inc42 https://inc42.com/buzz/it-ministry-seeks-interoperability-between-whatsapp-other-messaging-platforms/
3. Opt out of recommendation algorithms, AI-content labels: PIB ; India Today ; Business Standard
4. Stop tracking children for targeted advertising: PIB ; Inc42 ; Mint (24 Dec, DPDP and children)
5. VPN services to register and assist law enforcement: BusinessLine https://www.thehindubusinessline.com/news/centre-floats-consulation-paper-on-online-safety/article71853686.ece ; India Today ; Inc42 (The Hindu reads it as registering individual users, so the card says only "VPN services to register")
6. Grievances go platform → state → national: PIB ; Inc42 ; MediaNama https://www.medianama.com/2026/12/223-meity-platforms-online-harms-complaints-first/
7. Proposals, not rules. Whether a law is needed is decided after the consultation: The Hindu ; Business Standard ; Inc42
8. Over 66 lakh complaints of digital arrest and cyber fraud, about ₹55,000 crore, in the last five years (NCRB): PIB ; Inc42.
   idly's maths: 66,00,000 / 1,826 days = 3,614, so "over 3,600 a day".
9. WhatsApp third-party chats in Europe, one-to-one from Nov 2025 under the DMA: Meta https://about.fb.com/news/2025/11/messaging-interoperability-whatsapp-enables-third-party-chats-for-users-in-europe/ ;
   TechCrunch, 14 Nov 2025, "WhatsApp to launch third-party chat integration in Europe soon" (techcrunch.com; URL left out because its date path looks like a score) ;
   Engadget https://www.engadget.com/apps/whatsapp-enables-interoperability-with-two-other-messengers-in-the-eu-140000835.html .
   Group chats from 4 Dec 2026, starting with Balsio (formerly BirdyChat), optional: Meta https://about.fb.com/news/2026/12/messaging-interoperability-whatsapp-brings-group-messaging-to-third-party-chats-in-europe/ ;
   MacRumors (4 Dec 2026) https://www.macrumors.com/2026/12/04/whatsapp-group-chats-balsio-europe/

## Image provenance
- Unsplash, "person holding black android smartphone" (WhatsApp Messenger start screen), Mika Baumeister (@kommumikation),
  published 22 Apr 2020, "Free to use under the Unsplash License" (not Unsplash+):
  https://unsplash.com/photos/person-holding-black-android-smartphone-uKdkh25_wc0
- File: https://images.unsplash.com/photo-1587573578181-f3342274f4c7?fm=jpg&q=90&w=3000 → _work/2026-12-25-hourly-0756/desks/idlytech/cand_baumeister.jpg
  (dl.py ok: 3000x3749, faces [], sha256 343f5c44b77761a6). I opened and viewed it: only a hand and a wrist band, no face, no watermark.
- Framing: pipeline.framing ok (faces 0) → frame_b/cover_source.png. I set focal [0.5, 0.72] and zoom 1.25. Render scale 0.45 (downscaled).
- Not used before on any idly page (checked posts/ and queue/). No tag: the image is not WhatsApp's or Meta's own.
- Caption's last line = cover credit: "Photo: Mika Baumeister / Unsplash, Unsplash License".

## Notes for main
- checkcopy.py printed one "baseline (tn)" warning about Tamil Nadu comment-digest items. It does not apply to this caption.
- Same page, same app: the last WhatsApp post was 18 Dec (SIM binding), with a different cover. No other page has this story today.
- Christmas special not used. Tech still has 3 left; a peak run, and the news story was stronger.
