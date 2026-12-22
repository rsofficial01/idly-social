SKIP

# @idlynerd handoff, run 0756 (Tue 22 Dec 2026, morning peak)

**SKIP: no usable image.** The KING copy passed G1 and G2G3, but both lane renders came back with baked-in trailer lettering cut at the right edge, behind the headline and under the credit. The reviewer held both at LANE. There is no lettering-free official KING still in reach. The other two G1 candidates were killed at G1.

## Built (not publishable)
- **Headline:** SRK's KING Sells Over 5 Lakh Tickets Before Thursday's Release
- **Slides:** cover (lane image) / 8.35 LAKH: Sacnilk's advance count, block seats excluded, up from 5.26 lakh at 1 PM 21 Dec, about 17,000 an hour (idly's maths) / 1.55 LAKH: day-one tickets at PVR INOX and Cinepolis at midnight (Pinkvilla), up from 1.25 lakh a day earlier / 24 DEC: opens Thursday in Hindi, Tamil and Telugu, ₹363 average opening-day ticket, West Bengal fullest (47% vs India 19%, block seats excluded).
- Copy files in this folder: post.json, caption.txt, alt.txt (checkcopy OK). Lane copy: `queue/rejected/2026-12-22-idlynerd-0756-king-5-lakh-tickets/`. The numbers are as of 6:48 AM 22 Dec and go stale today.

## Facts and sources (2 each, as checked at G2G3)
- Over 5 lakh; 5.26 lakh tickets / ₹19.91 cr excl. block seats (6.92 lakh / ₹26.13 cr incl.) at 1 PM 21 Dec, per Sacnilk:
  https://www.bollywoodbubble.com/entertainment/box-office-reports/king-box-office-advance-booking-shah-rukh-khan-starrer-sells-nearly-7-lakh-tickets-3-days-before-release/ ; idly.news #4333 (Bollywood Bubble + Koimoi)
- 8.35 lakh / ₹29.55 cr excl. blocks (10.84 lakh / ₹38.65 cr incl.), 24-27 Dec shows, data 6:48 AM 22 Dec (single tracker, attributed on the slide, as agreed at G1):
  https://www.sacnilk.com/quicknews/King_2026_Overall_Advance_Booking_Report ; day 1 (₹363 ATP, West Bengal 47%, India 19% excl. blocks): https://www.sacnilk.com/quicknews/King_2026_First_Day_Advance_Booking_Report
- ~1.55 lakh day-one tickets in PVR INOX + Cinepolis at midnight 22 Dec; over 1.25 lakh a day earlier:
  https://www.pinkvilla.com/entertainment/box-office/king-advance-booking-box-office-shah-rukh-khan-and-siddharth-anands-film-sells-1-55-lakh-tickets-in-national-chains-2-days-ahead-release-1407061 ; https://www.pinkvilla.com/entertainment/box-office/king-advance-booking-box-office-shah-rukh-khans-action-thriller-sells-1-25-lakh-tickets-in-national-chains-3-days-ahead-release-1407036 ; https://boxofficeworldwide.com/box-office/king-advance-booking-shah-rukh-khan-125000-tickets-day-1/
- Opens Thu 24 Dec worldwide in Hindi, Tamil, Telugu: Bollywood Bubble (above) + Box Office Worldwide (above); Red Chillies' trailer titles say "In cinemas 24.12.26".

## Gates
| gate | id | outcome |
|---|---|---|
| G1 | 080703-idlynerd-G1-r1 | A KING BUILD (ceiling 14, conditional: 2-source cover number, one basis for block seats, attribute state figures); B Epic AI-training ban KILL (~9); C Doomsday record opening weekend KILL (~10, repeat topic, no new unlettered still) |
| G2G3 | 081146-idlynerd-G2G3-r1 | FIX: 4 copy fixes; picture plan and allowlist evidence PASS |
| G2G3 | 081401-idlynerd-G2G3-r1 | PASS |
| LANE v1 | 081937-idlynerd-LANE-r1 | HOLD/reject: Tamil trailer thumbnail (58Db4zncZ-Y) has baked-in lettering ("SHAH R..", Tamil title glyph, "A SIDDHA..", "TRAILE..") cut at the right edge and behind headline lines 1-2; credit over lettering. Main rejected it (dd9e3b4). |
| LANE v2 | 082503-idlynerd-LANE-r1 | HOLD: Telugu trailer thumbnail (4sqyWSNvxKs) has the same design and the same defects. Reviewer agrees: SKIP, no more attempts on lettered trailer thumbnails. |
No reviewer score file was written; there is no G4 PASS.

## Lane
- LANE 2026-12-22-idlynerd-0756-king-5-lakh-tickets: spec f7bcd44, rendered 1435305, **rejected by main (dd9e3b4)**.
- LANE 2026-12-22-idlynerd-0756-king-5-lakh-tickets-v2: spec pushed ~08:22, rendered (sitting in `queue/rendered/`). **Main: please `lane.py reject` it** with "baked-in trailer title lettering cut at right edge and behind headline; credit over lettering (same as v1)". Do not approve it.
- In both renders the lane passed over the Hindi trailer (ICA0FzFn1eE), most likely on framing (the report drops the reason). Framing is deterministic, so it won't work in a rerun either.
- Allowlist: Red Chillies Entertainment's YouTube channel was added by main in c9064cf (the desk's evidence: the redchillies.com footer link, then UCjJKg01HAP01xCLVhDmnLhw, then the oEmbed author_url; the reviewer checked it at G2G3). It stays useful for later KING stories, but its trailer thumbnails (Hindi/Tamil/Telugu) are lettered or don't frame. The Title Reveal (Uu2QK9Z9X5E) and Date Announcement (M3mfut2RdHk) are title cards by design. The reviewer ruled them out. T-Series' KING song and "(Audio)" uploads are album-art/title designs, or failed framing on 20 Dec.
- Photo: none downloaded or viewed by the desk (actor images go through the lane only). The faces check is the lane's: YuNet found 0. The reviewer saw one profile face, whole and clear of the headline.

## Tag
tag: none (no post). It would have been @redchilliesent: redchillies.com's own footer links instagram.com/redchilliesent/.

## Dropped and why
- Epic Games' AI-training ban (#4366): G1 KILL, ceiling ~9 (narrow audience, nothing to keep).
- Avengers: Doomsday record India opening weekend (#4284): G1 KILL (same topic as 19 Dec, figures unsettled ₹328.70-353.48 cr, no new unlettered still).
- Bigg Boss 20 result (#4310): not built (reaction/personal angle; contestant images lane-only).
- Halo film / Warcraft series (#4330): killed last night (~11), nothing new.
- Christmas OTT special (24-26 Dec premieres): no settled 2026 list in two sources this morning. Its covers would also be OTT trailer thumbnails, which carry the same lettering risk.
- A pivot scan for a people-free gaming story with send 2 (Epic's daily mystery game, BGMI Lite, GTA VI PC) found nothing dated and confirmed for today.

## Self-score
The KING copy self-scored 13 (original 1). The selfscores file now holds the round-2 GTA VI post's score.

## For later runs
KING opens Thu 24 Dec. Opening-day box office (25 Dec morning) is the next real milestone and fits the "mass Indian release fans are booking" learning. It needs a lettering-free official still first. One way: Red Chillies' or a streamer's newsroom page with a clean still, through og_image_official, which would need redchillies.com (or that page's domain) added to official_domains with evidence.

Handed off 08:28 IST. Main then asked for a pivot round. Its result is in posts/2026-12-22/idlynerd-0756-gta6-1-in-9-finished/handoff.md.
