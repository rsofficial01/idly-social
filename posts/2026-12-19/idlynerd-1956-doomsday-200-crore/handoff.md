# @idlynerd handoff, run 1956 (Sat 19 Dec 2026, evening peak)

**READY**: reviewer's last G4 verdict PASS 12/14 (hook 2, read 2, send 1, keep 1, reply 2, original 2, alone 2).
Folder: posts/2026-12-19/idlynerd-1956-doomsday-200-crore/ (01-04.jpg, post.json, caption.txt, alt.txt, meta.json, render_report.json).
Desk build, no lane. Publish with no idly.news article (`story_id` null; caption has a Sources line and no idly.news mention).

## Story
Avengers: Doomsday passed ₹200 crore net at the India box office on its third day (Sat 19 Dec; India release Thu 17 Dec). This is the
follow-up this morning's desk held for the round milestone: a **new milestone** (₹200 cr net, 2+ sources) and a **new cover still**
(Disney gallery still 7, Doom's mask in profile, never used by idly; earlier Doomsday covers were the smokey-walk teaser poster, the
marvel.com masthead Doom-from-behind and the Disney dr_doom front-on frame).
- Cover: "Avengers: Doomsday Passes ₹200 Crore in India in Just Three Days"
- 02: 3 DAYS / Thu+Fri about ₹195 crore net; Saturday took it past ₹200 crore; Saturday figures are live trade estimates
- 03 (idly's maths): ₹373 CR, Endgame's whole original 2019 India run, net; Doomsday has passed half of it (200/373.22 = 53.6%, "54%")
- 04: ₹421 average Saturday pre-sale ticket; 14.85 lakh Saturday tickets pre-sold excl. block seats; English, Hindi, Tamil, Telugu
- idly.news article: **none**.

## Tag
**@marvel**. Evidence: Marvel's own film page https://www.marvel.com/movies/avengers-doomsday links instagram.com/marvel (6 links in its
HTML, fetched with curl 19 Dec ~20:15 IST; the 17 Dec desk recorded the same). Marvel Studios owns the still. Not tagging @marvelstudios
(not linked from marvel.com).

## Gates
| gate | outcome | fixes |
|---|---|---|
| G1 (200816-idlynerd-G1) | A BUILD (ceiling 12), B King pre-sales KILL, C Dune: Part Three India KILL | every number 2-sourced (Sacnilk's live ₹257.54 cr kept off); "net" only where 2 sources say net; re-frame still 7 on the mask (not the glove); no Cyclops/g4/g5/g16/banner; no recap of 16/17 Dec numbers as the lead |
| G23 r1 (201448) | PASS | none |
| G23 r2 (201625) | PASS | delta: added slide 4 (₹421 ATP, 14.85 lakh tickets, languages) and one caption sentence |
| G4 (201731) | **PASS 12/14** | none; send 1 (3rd Doomsday post in 4 days), keep 1 |

## Main, please double-check
- The post clears the gate with no slack (12/14). Reviewer: don't run any other Doomsday-led post today; check `queue/approved/` for
  @idlynerd before publishing (empty at 20:18 IST).
- Saturday numbers are live. If the final Saturday figure is out before you publish, nothing on the cards needs changing (they say
  "past ₹200 crore" and "about ₹195 crore" for Thu+Fri, not the live total).
- Facts (2+ URLs each, full list in meta.json):
  - ₹200 cr net crossed on Day 3: https://www.sacnilk.com/quicknews/Avengers_Doomsday_2026_Box_Office_Collection_Day_3 (7:03 PM, "officially
    crossed the ₹200 Crore net mark") ; https://www.bollywoodhungama.com/news/box-office-special-features/avengers-doomsday-box-office-day-3-rs-250-crores-within-striking-distance-marvel-biggie-crosses-rs-228-crores-by-saturday-afternoon/
    (₹228.45 crore by 12:38 PM; net/gross not stated, so the caption gives it without "net")
  - Thu+Fri about ₹195 cr net: Sacnilk (126.50 + 69.15) ; Koimoi https://www.koimoi.com/box-office/avengers-india-box-office-day-3-advance-sales-morning-occupancy-prediction-hits-another-50-crore-day-with-pre-sales-entering-top-5-saturdays-already/ (195 crore)
  - Endgame original run ₹373.22 cr net: https://www.koimoi.com/box-office/avengers-endgame-encore-india-box-office-closing-collection-ends-its-glorious-run-pushes-the-total-past-400-crore-net/ ;
    https://www.bollywoodhungama.com/movie/avengers-endgame-english/box-office/ ; Sacnilk records page (₹373.05 Cr)
  - ₹421 ATP, 14.85 lakh Saturday tickets excl. blocks: https://www.sacnilk.com/quicknews/Avengers_Doomsday_2026_Third_Day_Advance_Booking_Report ; Koimoi Day 3 article (above)
  - Languages: Sacnilk Day 3 table ; Esquire India 16 Dec (URL in meta.json)
- Image: https://lumiere-a.akamaihd.net/v1/images/g_disneymovies_avengers_doomsday_7_02a1ebff.jpeg from https://movies.disney.com/avengers-doomsday
  (1300x730, official studio still, credit "Image: Marvel Studios"; dl.py faces 0; plain 4:5 crop x 716-1300, framing 1.85x sharpened;
  reviewer: slightly soft, acceptable at phone size).

## Candidates
1. **Built**: Doomsday ₹200 crore net in 3 days (new round milestone, new still; what many Indians are booking this weekend).
2. **Dropped**: Shah Rukh Khan's King India pre-sales for 24 Dec (idly 4101): no round milestone confirmed in 2 sources tonight; the only
   image route is the lane via the Red Chillies channel, which is not allowlisted; already a slide on 18 Dec. G1 KILL.
3. **Dropped**: Dune: Part Three's India opening against Doomsday: no Day 1/2 actuals in 2 sources, narrow audience (send 1), stills show
   actors and the Warner Bros. channel is not allowlisted. G1 KILL.
