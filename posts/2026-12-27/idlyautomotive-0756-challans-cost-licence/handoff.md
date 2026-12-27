# Hand-off: idlyautomotive-0756-challans-cost-licence (27 Dec 2026, 07:56 run)

**Status:** READY. G4 PASS 13 (082526-idlyautomotive-G4). Final score: 12/14, the lower of the desk's and the reviewer's score on each check:
hook 2, read 2, send 2, keep 1 (reviewer), reply 2, original 1 (desk), alone 2.
**Tags:** none. The cover is an independent photographer's Unsplash photo, not a brand image.
**idly.news:** no (`idly_article: false`, `story_id: null`).

## Story
The Union Cabinet has approved amendments to the Motor Vehicles Act, a senior government official told PTI on Fri 25 Dec.
Under the amendments, repeat offenders whose penalty points cross a set limit could have their licence suspended or
cancelled. The bill is "likely to be introduced in Parliament next week" (the winter session ends 30 Dec). Other proposals:
- A driving test for anyone with a challan history, even at early renewal, and for drivers aged 75+.
- A medical certificate only from age 60, not 40.
- Cars can stay in another state for 5 years before re-registration, up from 1 year.
- An RC's 15 years run from the purchase date.
- A hearing before any RC is suspended.
- Drivers aged 16+ can drive EVs of up to 1,500 W and 40 km/h.

idly's maths: 1,500 W is 6x the power limit of today's licence-free e-scooters (250 W, 25 km/h).

## Slides
1. Cover: "Too Many Challans Could Soon Cost You Your Driving Licence". Photo: Prem Pradeep / Unsplash (focal [0.5,1.0], zoom 1.1).
2. 75+ / Age From Which Drivers Would Need a Driving Test. Bullets: points past a set limit could suspend or cancel a licence; a challan history would also mean a test, even renewing early; medical certificate from 60, not 40.
3. 5 YEARS / Your Car Could Stay in Another State Before Re-Registering. Bullets: up from one year today; RC's 15-year validity from purchase; a hearing before any RC suspension.
4. 1,500 W / EV Motor Power Proposed for Drivers Aged 16 and Up. Bullets: top speed up to 40 km/h; 6x the power of today's licence-free e-scooter limit (250 W, 25 km/h); not law until Parliament passes it, and the session ends 30 Dec.

## Gates
| gate | packet | answer |
|---|---|---|
| G1 | 080837-idlyautomotive-G1 | A BUILD (ceiling 12-13; conditions: no "24 points", no Cabinet date, like-for-like 6x, "proposed" on every slide, framing); B Honda ABS 2027 KILL (~10, single-source scoop); C Sonet 6 lakh KILL (~9, narrow send) |
| G2G3 | 081320-idlyautomotive-G2G3 | FIX: slide 2 "Any challan history" -> "A challan history" |
| G2G3 | 081444-idlyautomotive-G2G3 | PASS |
| G4 | 082526-idlyautomotive-G4 | PASS 13 (keep 1: proposals with no effective date) |

(A first G4 submit at about 08:15 was refused by gate.py because the packet mentioned the score file. It was resent at 08:25.)

## Facts and sources
- Cabinet approval; points past a threshold -> suspension or cancellation; official spoke Friday; bill likely next week:
  PTI via Business Standard https://www.business-standard.com/india-news/repeat-traffic-offenders-may-lose-dl-under-revised-motor-vehicles-act-126122500248_1.html ;
  Business Standard https://www.business-standard.com/india-news/traffic-rules-repeat-offenders-driving-licence-suspension-motor-vehicles-bill-126122500294_1.html ;
  The Pioneer https://dailypioneer.com/india/motor-vehicles-act-to-get-tougher-penalty-rules
- Test for challan history and for 75+; medical certificate 40 -> 60; 5 years in another state (from 1); RC 15 years from purchase:
  PTI/BS; The Pioneer; Business Today https://www.businesstoday.in/india/story/govt-proposes-changes-to-motor-vehicles-act-repeat-offenders-may-lose-dl-renewed-driving-tests-for-75-and-above-575661-2026-12-25
- Hearing before RC suspension; 16+ EVs up to 1,500 W / 40 km/h: PTI/BS; The Pioneer
- Licence-free e-scooter limit 250 W / 25 km/h: Autocar India https://www.autocarindia.com/industry/power-and-weight-limits-for-low-speed-electric-two-wheelers-under-scrutiny-439907 ;
  Deccan Herald https://www.deccanherald.com/india/karnataka/bengaluru/licence-free-but-are-they-safe-legal-loophole-lets-e-scooter-brands-pitch-their-vehicles-to-minors-4161960
- Winter session 21-30 Dec: Deccan Herald https://www.deccanherald.com/india/parliament-winter-session-from-december-21-to-30-4242330 ;
  Outlook https://www.outlookindia.com/national/parliament-winter-session-from-dec-21-to-dec-30-christmas-holiday-to-be-taken-care-of-rijiju-2
- Auto reference: Team-BHP https://www.team-bhp.com/news/negative-points-could-get-dl-cancelled-under-revised-mv-act
- Dropped: the "around 24 points" figure. It traces only to The Times of India.

## Photo
- Page: https://unsplash.com/photos/IqAe30PIoFM. Prem Pradeep, "Vehicles in heavy traffic", Bengaluru, Unsplash License (not Unsplash+).
- Image: https://images.unsplash.com/photo-1672084305848-b151e89a8a78?fm=jpg&q=85&w=3000 (3000x4500, faces 0, viewed).
- Edits: idly blurred the truck-mirror reflection and two number-plate areas. Nothing else changed.
- Framing: `_work/2026-12-27-hourly-0756/desks/idlyautomotive/frame/cover_source.png`, upscale 0.36.
