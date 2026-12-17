# Handoff: @idlynerd, Thu 17 Dec 2026, run 07:56 (peak)

**Status: BUILD via the OFFICIAL IMAGE LANE. Main must push the spec. G4 is still to run on the lane render.**

- Spec (validated, `python3 pipeline/lane.py validate` -> ok):
  `_work/2026-12-17-hourly-0756/desks/idlynerd/lane-ramayana-jiohotstar-rental.json`
  (a copy is in this folder as `lane-spec.json`). Push it as
  `queue/pending/2026-12-17-idlynerd-0756-ramayana-jiohotstar-rental.json`. The spec has no `slug` field, so any file name
  validates. created_at 2026-12-17T08:17:04+05:30, so it goes stale at 16:17 IST.
- No 01.jpg here: the lane renders the slides to `queue/rendered/<slug>/`. The detail-slide layout tests (rendered with a
  stand-in cover that is not used) are at `_work/2026-12-17-hourly-0756/desks/idlynerd/layout-0{2,3,4}.jpg`. No overflow,
  no credit collision.

## Story
Ramayana: Part One reaches JioHotstar today, 17 Dec, as an extended edition. It is JioHotstar's first rental (TVoD) title,
so regular plans don't include it. This is this week's "New on OTT" special (due Thu/Fri). It is led by the year's biggest
Indian film arriving at home, and the post adds the other three 17 Dec releases: Chor Nikal Ke Bhaga 2 and Unaccustomed Earth
(Netflix) and Call Me Bae S2 (Prime Video). It counts as a new milestone (the streaming premiere, not a box-office follow-up)
and has a new cover still. It is not a Christmas special (Christmas count stays at 0 of 4).

**Headline:** Ramayana Streams on JioHotstar Today, but Subscribers Must Pay Extra
**Format:** cover (lane: JioHotstar promo still) + 3 detail slides
- 02: 17 DEC / Ramayana Extended Edition Streams on JioHotstar / First rental title: subscription plans don't include it · Adds never-before-seen footage, JioHotstar says · 7 languages, Bhojpuri for the first time
- 03: 42 DAYS / Ramayana's Gap From Cinemas to JioHotstar / In cinemas 5 Nov; on JioHotstar 17 Dec · ₹1,900 crore+ worldwide in its first 37 days · idly's maths: over ₹51 crore a day, on average
- 04: 3 MORE / Also New on OTT in India Today / Netflix: Chor Nikal Ke Bhaga 2 (Hindi) · Netflix: Unaccustomed Earth, from Jhumpa Lahiri's stories · Prime Video: Call Me Bae Season 2
**Tags:** none. @jiohotstar appears only in JioHotstar's YouTube description. jiostar.com links only @jiostar.

## Gates
| Gate | Packet | Outcome |
|---|---|---|
| G1 angle | idlynerd-G1-r1 | A: BUILD, ceiling 13, with 4 fixes. B (Christmas releases) and C (Doomsday opens) were NO BUILD at ceiling 10. |
| G2G3 words + picture plan | idlynerd-G2G3-r1 | Words FIX (Rangbaaz had no ZEE5 date; slide-3 maths unclear; Dhurandhar bullet). Picture plan PASS. |
| G2G3 | idlynerd-G2G3-r2 | **PASS** (optional change applied: slide 4 stat "3 MORE") |
| G4 finished card | not run | **Pending on the lane render.** The reviewer will HOLD if: lettering is burned in across the subject, a face or crown sits under the logo, a face is cut by the edge, or the ~1.9x upscale looks soft. |

How the G1 fixes were handled:
- No rental price anywhere. JioHotstar never published one. Only small Telugu film sites carry ₹99/₹199/48 h.
- The "Subscribers Must Pay Extra" claim rests on 2 sources: JioStar 21 Oct ("access it separately") and Esquire India.
- The cover is a NEW JioHotstar promo, not the earlier trailers.
- There is one list slide.

## Scores
- Desk self-score: **13/14** (hook 2, read 2, send 2, keep 2, reply 2, original 1, alone 2). Notes in `self-score.json`.
- Reviewer: G1 predicted a ceiling of 13 (reply 1). There is no G4 score yet. The post's score will be the per-check minimum, so
  the likely result is 12 (reply 1, original 1). If keep is cut to 1 for the missing price, it drops to 11 and the post fails.

## Facts main must re-check (each with 2 URLs)
1. Streams on JioHotstar from 17 Dec 2026; extended edition with never-before-seen footage; JioHotstar's first TVoD title;
   7 languages, Bhojpuri for the first time.
   https://www.jiostar.com/news/jiohotstar-and-prime-focus-studios-come-together-to-bring-indias-generational-cinematic-phenomenon-namit-malhotras-ramayana-to-every-indian-home-on-17th-december/
   https://www.hollywoodreporterindia.com/features/insight/ramayana-extended-cut-of-ranbir-kapoor-and-yashs-epic-sets-december-17-premiere-on-jiohotstar
2. Regular subscription doesn't include it; viewers pay separately.
   https://www.jiostar.com/news/namit-malhotras-ramayana-and-jiohotstar-join-hands-to-reimagine-digital-access-to-indias-biggest-epic/
   https://www.esquireindia.co.in/entertainment/what-to-stream/ramayana-ott-release-when-and-where-to-watch-ranbir-kapoor-sai-pallavi-and-yash-pay-per-view-jiohotstar-stream-free-online
3. In cinemas 5 Nov 2026. 42 days to 17 Dec is idly's maths.
   The JioStar 21 Oct and THR India 11 Dec URLs above.
4. Over ₹1,900 crore worldwide by 11 Dec, which is 37 days in. ₹1,900 / 37 = ₹51.35 crore a day (idly's maths).
   The JioStar 11 Dec URL above, plus THR India (₹1,926 crore in 36 days, citing Sacnilk).
5. Dhurandhar The Revenge drew 50 million viewers in its JioHotstar opening weekend in June (caption only).
   https://www.jiostar.com/news/dhurandhar-the-revenge-becomes-the-biggest-ever-digital-launch-opening-to-50-million-viewers-on-jiohotstar/
   https://www.dtnext.in/entertainment/ott/dhurandhar-the-revenge-becomes-jiohotstars-biggest-digital-launch-with-50-million-viewers
6. Chor Nikal Ke Bhaga 2 on Netflix, 17 Dec, in Hindi.
   https://www.theweek.in/news/entertainment/2026/12/03/chor-nikal-ke-bhaga-2-netflix-release.html
   https://www.sacnilk.com/news/yami-gautams-chor-nikal-ke-bhaga-2-trailer-out-streams-on-netflix-from-december-17
7. Unaccustomed Earth on Netflix, 17 Dec, with Freida Pinto and Siddharth, based on Jhumpa Lahiri's stories.
   https://www.netflix.com/tudum/articles/unaccustomed-earth-jhumpa-lahiri-series-cast-photos
   https://www.esquireindia.co.in/entertainment/what-to-stream/new-ott-releases-this-week-december-14-20-2026-9-new-shows-and-movies-on-prime-video-jiohotstar-and-more
8. Call Me Bae Season 2 on Prime Video, 17 Dec.
   https://www.hollywoodreporterindia.com/features/insight/call-me-bae-season-2-prime-video-announces-december-release-date-for-ananya-panday-show
   https://www.theweek.in/news/entertainment/2026/11/28/call-me-bae-season-2-release-date-prime-video.html

## Image provenance
The lane resolves the image (the desk did not download or view it, because it shows people):
1. `youtube_official` https://www.youtube.com/watch?v=Au4VcK_h6zQ: "Namit Malhotra's Ramayana | Promo | ... | JioHotstar",
   uploaded 16 Dec 05:31 UTC. oEmbed author_url is https://www.youtube.com/@JioHotstar (allowlisted). The lane's credit will be
   "Image: JioHotstar (official trailer)".
2. Fallback `youtube_official` https://www.youtube.com/watch?v=EYsEENhemrc: "Namit Malhotra's Ramayana (Extended Version) |
   17th December | JioHotstar", the campaign film linked from JioStar's 11 Dec release. Same channel. The credit would be
   "Image: JioHotstar (official video)". In that case, change the last line of `caption.txt` here to match (the lane appends the
   right one itself).

Neither has been an idly cover before. The World Of Ramayana trailers (iDK6s4-2lm4, lNaSdnz2I8g) are left out because both
failed lane framing on 20 Nov. The DNEG banner is left out because it was the 21 Nov cover. JioStar's press key art was tried
through dl.py and refused (4 faces). **If both attempts fail framing: SKIP. Do not use a text cover.**

## Open risks
- **Lane timing:** the lane renders 10-30+ min after main pushes. G4 (the reviewer on the lane slides) has to happen before
  `lane.py approve`. Peak ends at 10:00.
- **Image quality:** a 1280x720 thumbnail cropped to 4:5 is about 1.9x. It may be soft, or a promo frame may carry title or
  date lettering. The reviewer will HOLD for either.
- **Price absent:** most readers will ask "how much?". The caption says JioHotstar's announcements don't state the price.
  If main finds the price on JioHotstar's own India page today, it can be added to the caption with that page plus 1 outlet.
  Reports give ₹99 for mobile only and ₹199 for all devices, 48 h (NTV English, Cinejosh). These are NOT used.
- **Live status:** I could not confirm from here that the title is live in the app yet (the India pages geo-redirect). The
  official date is 17 Dec, and "Today" holds all day.
- **Ramayana fatigue:** learnings say Ramayana box-office follow-ups got 0. This post is the streaming premiere with a new
  still, and nerd has not posted Ramayana since 23 Nov.
- `queue/approved/` has no idlynerd item now, so there is nothing to wait for.

## Dropped candidates and why
- Christmas Releases: In Cinemas and on OTT (Doomsday 17, Dune: Part Three 18, King 24 Dec): G1 NO BUILD, ceiling 10. It
  repeats yesterday's Doomsday, the King date is thin, and there is no image.
- Avengers: Doomsday opens today (idly #3687): G1 NO BUILD, ceiling 10. It is a follow-up 12 h after the 50-lakh post with no
  new milestone. Day-1 numbers come 18 Dec, which is a good next post if paired with a new no-person still.
- Rangbaaz Season 4 (ZEE5, 18 Dec): only aggregator lists, and announcement pieces say no date was revealed. Cut at G2.
- O.M: Operation Mole (Netflix, 18 Dec, idly #3497): outlets say Netflix hasn't confirmed it. Aakasamlo Oka Tara and Melcow
  Pondicherry had one list each. Not used.
- Eetha ₹84 crore (#3668), Monster postponed (#3608): weaker than a mass premiere today, and both need lane images.
