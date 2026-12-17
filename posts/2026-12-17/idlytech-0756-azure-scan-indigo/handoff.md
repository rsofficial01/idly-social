# Handoff: @idlytech, Thu 17 Dec 2026, 07:56 IST run (peak)

**Folder:** posts/2026-12-17/idlytech-0756-azure-scan-indigo (01.jpg-04.jpg, render_report.json, post.json, caption.txt, alt.txt, meta.json, self-score.json)

## Story
Microsoft's preliminary post-incident review (Azure status history, Tracking ID YG6T-SK8, published Wed 16 Dec US time) says one of its own internal, authorised security scans triggered a latent ("dormant") bug in Host Agent, the software that manages each Azure server's health. The servers went offline to protect data, which caused the 13-14 Dec Azure Storage outage. On Mon 14 Dec IndiGo cancelled 287 of 2,253 scheduled flights and 51,264 passengers were hit, the Civil Aviation Ministry said. This is a new milestone on a 3-day-old outage: GeekWire first reported the cause at 07:55 IST today, and I found no Indian outlet with it yet. The angle is the tech cause, with India's stake. @idlynews may carry IndiGo in the Morning Brief, so this card leads with Microsoft's admission and uses no IndiGo photo.

- **Headline (cover):** 287 IndiGo Flights Cancelled. Microsoft Blames Its Own Security Scan
- **Format:** news carousel, cover + 3 detail slides (cause / IST timeline + idly's maths / IndiGo numbers + refund options)
- **Tags:** none. I found no Instagram link on Microsoft's own newsroom or India pages, so the handle is unconfirmed.
- **idly_article:** false. The caption has a Sources line and no idly.news mention. Related: idly #3666 (IndiGo cancellations).

## Gates
| Gate | Packet | Outcome |
|---|---|---|
| G1 angle | idlytech-G1-r1 | BUILD candidate 1 (ceiling 13) on one condition: a 2nd source for the "security scan" trigger. Muse India: NO BUILD (ceiling 10). Tech Gifts by Budget: NO BUILD (ceiling 11). |
| G2+G3 words + picture | idlytech-G2G3-r1 | Words PASS with 1 FIX (slide 3 "90%" was unclear; changed to "10+ hours ran after the scan ended: idly's maths", and the caption now matches). Picture PASS. |
| G4 finished card | idlytech-G4-r1 | PASS, 13/14 |

## Scores
| | hook | read | send | keep | reply | original | alone | total |
|---|---|---|---|---|---|---|---|---|
| Desk (self) | 2 | 2 | 2 | 1 | 2 | 2 | 2 | 13 |
| Reviewer G4 | 2 | 2 | 2 | 1 | 2 | 2 | 2 | 13 |
| **Post (per-check min)** | 2 | 2 | 2 | 1 | 2 | 2 | 2 | **13/14** |

The reviewer gave keep 1 because the slide dates are past events or Microsoft's fix ETA, with no reader deadline.

## Facts main must re-check (each with 2 URLs)
1. **The scan triggered a latent Host Agent defect.** Servers were taken offline to protect data. Microsoft found no evidence of malicious activity or unauthorised access. Microsoft expects the permanent fix by April 2027, with the final review in about two weeks.
   - https://azure.status.microsoft/en-us/status/history/ (Preliminary PIR YG6T-SK8)
   - https://www.geekwire.com/2026/microsoft-says-its-own-security-scan-set-off-sundays-azure-storage-outage/ (behind Cloudflare; I read it via https://www.geekwire.com/feed/)
2. **Timeline.** Impact began at 17:20 UTC (10:50 pm IST Sun 13 Dec). The scan ended at about 18:25 UTC (11:55 pm IST). More than 99.9% was back at 04:30 UTC (10:00 am IST Mon) and the rest at 11:55 UTC (5:25 pm IST). Same two URLs; GeekWire's Pacific times match.
3. **idly's maths.** The outage ran 11 h 10 min (670 min) until 99.9% was back. 605 min (10 h 5 min) of that came after the scan ended. 287/2,253 = 12.7%.
4. **IndiGo numbers.** 287 of 2,253 scheduled flights were cancelled (458 had departed) and 51,264 passengers were affected, per the Civil Aviation Ministry.
   - https://swarajyamag.com/infrastructure/indigo-restores-check-in-systems-after-global-microsoft-azure-outage-eyes-normalisation-of-flight-operations-by-late-evening
   - https://www.deccanherald.com/india/51000-passengers-hit-by-indigo-cancellations-operations-may-normalise-by-late-evening-says-ministry-4253473 (blocks WebFetch; curl worked)
   - also https://thenextweb.com/news/indigo-flights-cancelled-microsoft-azure-outage (Reuters/MoCA)
5. **IndiGo's options.** Passengers could take "a full refund or a free move on the same sector".
   - https://www.businesstoday.in/india/story/indigo-cancels-flights-tweaks-schedules-as-microsoft-azure-outage-hits-ops-offers-full-refunds-572982-2026-12-14
   - https://inc42.com/buzz/indigo-restores-systems-after-microsoft-azure-outage-around-12-of-flights-cancelled/

## Image provenance
- **Image:** Microsoft newsroom (Microsoft Source) press image of Microsoft's datacenter facility in the Village of Mount Pleasant, Wisconsin (aerial).
- **Page:** https://news.microsoft.com/source/2026/06/23/microsoft-completes-construction-on-first-datacenter-facility-in-mount-pleasant-wisconsin/
- **File:** https://news.microsoft.com/source/wp-content/uploads/2026/06/2026_05_26_MKE0304-6-1920.jpg
- **Details:** 1920x1080. dl.py found 0 faces. I viewed it: no people, no watermark, no text.
- **Credit:** "Image: Microsoft" on the cover and as the caption's last line.
- **Framing:** pipeline.framing gave focal [0.5, 0.5], zoom 1.0, upscale 1.25x.
- **Wording:** this is Microsoft's own datacenter. Neither the card nor the alt text calls it a site hit by this outage; keep it that way.
- **Commons attempt:** the Commons option the reviewer approved at G1 (Wenatchee Azure datacenter, Tedder, CC BY 4.0) could not be downloaded. upload.wikimedia.org returned HTTP 429 (retry-after 600) on every try from 07:55 to 08:21. Other desks may hit the same limit.

## Open risks
- **The PIR is preliminary.** Microsoft's Final PIR (in about 14 days) may add to or revise details. GeekWire is so far the only outlet with the scan trigger.
- **Cancellation counts differ by source and time:** 269 (Business Today), about 270 (YourStory), 280+ (Inc42/DH headline), 287 (MoCA via Swarajya/DH/TheNextWeb/GeekWire). The card uses the ministry's 287 and 2,253.
- **Overlap with @idlynews.** If @idlynews leads the Morning Brief with IndiGo, the two cards are on different pages with different covers, so the same-page 2-hour rule doesn't apply. Main may still want to stagger them.
- **Cover layout.** Line 2 ("Blames") ends about 20 px from the vertical credit. Don't lengthen the cover headline.
- **Lane queue.** Check queue/approved/ for idlytech before publishing (learnings [schedule]).

## Dropped candidates
- **Meta's Muse launches in India** (idly #3440; 15-16 Dec): G1 NO BUILD, ceiling 10. It was about 23 h old and iOS/WhatsApp only (Android "coming soon"). India prices conflict across outlets: Power ₹1,599 (TechCrunch), ₹1,799 (Croma/Elets) or ₹1,999 (ETV Bharat), and Meta's own posts give no prices. There was no face-free image: dl.py refused Meta's India hero (1 face), and the 11 Nov mascot cover can't be reused.
- **Tech Gifts by Budget (Christmas, day 2):** G1 NO BUILD, ceiling 11. A peak run doesn't swap news for a special, and the prices were not yet checked. Christmas count for @idlytech stays 0 of 4.
- **Meta WhatsApp/Instagram/Facebook outage (idly #3656):** the outage was on Mon 14 Dec, not 16 Dec night. It's 3 days old with no cause or other new milestone from Meta.
- **Google Gemini Agent (idly #3579):** US, Canada, Australia and South Korea only, not India.
- **Atomberg:** listing is 18 Dec. There's no new milestone today, and the allotment post ran yesterday.
- **Also scanned, all weaker:** Starlink spectrum request (Inc42, report), NPCI MyUPI with 12 apps, UIDAI post-quantum order, Vivo V80 FE (price only at its 12 pm launch), Inc42/Entrackr funding rounds (all small).
