# Handoff: @idlynerd, Thu 17 Dec 2026, run 07:56, RETRY v2 (official image lane)

**Status: BUILD via the lane. Main has to push v2 now. G4 runs on the lane render.**
v1 (folder `posts/2026-12-17/idlynerd-0756-ramayana-jiohotstar-rental/`, left as it was) was rejected at lane framing: for both
JioHotstar videos, "no crop keeps every face inside y 190-702 and clear of the edges".

## Push
- Spec: `_work/2026-12-17-hourly-0756/desks/idlynerd/lane-ramayana-jiohotstar-rental-v2.json` (validate: ok; a copy is here as
  `lane-spec.json`). Push it as `queue/pending/2026-12-17-idlynerd-0756-ramayana-jiohotstar-rental-v2.json`.
- created_at is 08:23:58 IST, so it goes stale at 16:23.
- After the render, submit G4 with the desk name `idlynerd`. The packet is ready:
  `python3 _work/2026-12-17-hourly-0756/tools/gate.py submit idlynerd G4 _work/2026-12-17-hourly-0756/desks/idlynerd/G4-v2.md queue/rendered/2026-12-17-idlynerd-0756-ramayana-jiohotstar-rental-v2/0{1,2,3,4}.jpg`
  The post's score is the per-check minimum of the reviewer's G4 score and `self-score.json` (13). Approve only at 12 or more.

## Copy (unchanged from v1, G2G3 r2 PASS)
- **Headline:** Ramayana Streams on JioHotstar Today, but Subscribers Must Pay Extra
- 02 · 17 DEC / Ramayana Extended Edition Streams on JioHotstar
- 03 · 42 DAYS / Ramayana's Gap From Cinemas to JioHotstar (idly's maths: over ₹51 crore a day)
- 04 · 3 MORE / Also New on OTT in India Today (Chor Nikal Ke Bhaga 2 and Unaccustomed Earth on Netflix, Call Me Bae S2 on Prime Video)
- Caption: `caption.txt`. Its last line assumes the first attempt is used ("Image: World Of Ramayana (official trailer)"). The
  lane appends whatever credit it actually used. If a T-Series video is used, the credit becomes "Image: T-Series (official video)".
- Tags: none (neither image owner's handle was confirmed on its own site).

## Image chain (G2G3 r3 PASS; order as the reviewer asked)
Each video is oEmbed-confirmed from an allowlisted channel. I pre-counted faces with dl.py: each thumbnail has exactly ONE face.
I did not keep or view the files. None of these has been an idly cover before.
1. Y54oAi249DM: "RAMAYANA: RISE OF A LEGEND - NEW TRAILER IN MALAYALAM" (@WorldOfRamayana)
2. j6HjaFvXQJw: "Ramayana: Ravana Tandav (HINDI)" (@WorldOfRamayana)
3. dEZnnoeOfyQ: "Ramayana: Ravana Tandavam (TAMIL)" (@WorldOfRamayana)
4. UH2gjBlnbXs: "Ramayana: Ram Aarti - Siyavar Ram Ji (Full Video)" (@tseries). Last resort because of song-title lettering.
5. QUuo3L2Voec: "Ramayana: Sita's Aspiration (Full Video)" (@tseries). Last resort.

What I tried for a no-face image first (option 1), and why none worked:
- These were all refused by dl.py for faces: JioStar's press key art (4 faces), the JioStar "TRIO" art (3), ReDefine's 3840
  thumbnail (1), DNEG's GPWR thumbnail (1), and both JioHotstar video thumbnails.
- Of 37 World Of Ramayana thumbnails, only 4 had 0 faces. None is a film still: a "Pratham Sankalp Live" title card, two
  Ramlila documentary episodes, and a Sadhguru talk.
- The DNEG our-work page has only the 21 Nov banner. The DNEG LA premiere and ReDefine CinemaCon pages are event photos of people.

## Gates
| Gate | Packet | Outcome |
|---|---|---|
| G1 | idlynerd-G1-r1 | BUILD (ceiling 13) with fixes |
| G2G3 | idlynerd-G2G3-r1 / r2 | FIX, then PASS |
| Lane v1 | lane render | REJECTED at framing (both JioHotstar videos) |
| G2G3 picture | idlynerd-G2G3-r3 | PASS, with the fallback order fixed (World Of Ramayana first, T-Series songs last) |
| G4 | after main pushes v2 | pending. Reviewer HOLDs: lettering over the subject; a face, crown or head under the logo or cut off; a soft ~1.9x upscale; doesn't read as Ramayana at phone size |

## Facts main must re-check
Same as v1. The list with 2 URLs per fact is in `posts/2026-12-17/idlynerd-0756-ramayana-jiohotstar-rental/handoff.md`
and in `meta.json` here.

## Risks
- **All 5 attempts could fail framing.** If so: SKIP, with no text cover and no earlier cover.
- **Render timing:** the render takes 15-30 min after the push. G4 then has to finish before the 09:30 hard stop.
- **Thumbnail lettering:** the new trailer's thumbnail may carry lettering. The reviewer holds for it.
- **No price:** the rental price is not anywhere in the post (JioHotstar never published it).
- **Live status:** I could not check that the film is already live in the app.
