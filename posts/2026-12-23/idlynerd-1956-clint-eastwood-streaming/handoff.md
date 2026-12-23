READY posts/2026-12-23/idlynerd-1956-clint-eastwood-streaming

## The story
Clint Eastwood died on Tuesday, 22 December, aged 96, at his home in Carmel, California (natural causes, family statement via
spokesperson Susie Arons, per AP). Career only: Best Picture and Best Director twice (Unforgiven 1992, Million Dollar Baby 2004),
last film as director Juror #2 (2024). India angle: six of his films rent for ₹129 each on Apple TV in India tonight (buy ₹149-499).

- Format: news carousel (cover + 2 detail slides). Christmas special: no. story_id null, idly_article false (Sources line, no
  idly.news/bio line). Main suggested this lead; idly.news #4625 is the same story but the post doesn't link to it.
- Headline: "Clint Eastwood, 96, Dies: Where His Films Stream in India"
- Score: reviewer PASS 12/14 (send 1, reply 1); desk 12/14 (same checks). Per-check minimum: 12.

## Gates
| id | gate | verdict | what I fixed |
|---|---|---|---|
| 202933-idlynerd-G1 | G1 | BUILD (ceiling 13); image FIX: the 4:5 crop must keep his name above the headline; copy conditions | cropped left (focal 0.41) and showed a rendered preview; "two Best Picture and two Best Director" wording; dropped JustWatch-only subscription listings |
| 203526-idlynerd-G2G3 | G2G3 | FIX: slide 2 must name Eastwood; picture PASS | label changed to "Eastwood's Best Picture and Best Director Oscars", re-rendered |
| 203618-idlynerd-G4 | G4 | PASS 12/14, layout PASS | none |
(The same evening: Doomsday G1 201037, G2G3 201831, G4 202217 HOLD, both lane specs dropped; see the desk handoff.)

## Facts and sources
- Death, date, place, cause, spokesperson: AP via WTOP (23 Dec 9:58 AM)
  https://wtop.com/national/2026/12/clint-eastwood-iconic-movie-star-and-oscar-winning-director-dies-at-96/ (died Tuesday at his
  Carmel ranch, natural causes, statement from family spokesperson Susie Arons); Screen Rant (22 Dec 8:44 PM EST)
  https://screenrant.com/clint-eastwood-death-obituary/ (died Tue 22 Dec at his Carmel home; Arons confirmed to the NYT). Main also
  cites NPR, Rolling Stone, NBC News and TVLine.
- Best Picture + Best Director for Unforgiven (1992) and Million Dollar Baby (2004): AP (WTOP) and Screen Rant, both above.
- Last film as director Juror #2 (2024): Screen Rant ("Last film as director: Juror #2 (2024)"); AP names it his most recent
  directing work; Apple's India store has a release date of 2024-12-03. Written "Juror No. 2" (its alternate title) because "#2"
  counts as a hashtag.
- India prices, from Apple's own India storefront (iTunes lookup API, country=in, queried 23 Dec evening; the reviewer re-queried three):
  Gran Torino rent ₹129 / buy ₹499 (id 523502254); Million Dollar Baby ₹129 / ₹199 (1649399236); Dirty Harry ₹129 / ₹149
  (530783541); Sully ("Sully: Miracle on the Hudson") ₹129 / ₹149 (1145038137); American Sniper ₹129 / ₹149 (948537335);
  Juror #2 ₹129 / ₹149 (1776110241). URL pattern: https://itunes.apple.com/lookup?id=<id>&country=in . Apple TV India title pages
  (tv.apple.com/in/movie/...) return 200 for each. Second source: JustWatch India lists Apple TV rent/buy for each title:
  https://www.justwatch.com/in/movie/gran-torino , /million-dollar-baby , /dirty-harry , /sully , /american-sniper , /juror-2
- Dropped, because only JustWatch had them and the platform pages are region-locked from here: Prime Video (Million Dollar Baby,
  Sully, American Sniper), Netflix and JioHotstar (Juror #2), and Unforgiven (Amazon rental only).

## Image
- Eastwood's own forecourt slab at the TCL (Grauman's) Chinese Theatre, Hollywood Blvd: "8/21/84 You Made My Day / Clint
  Eastwood" with handprints. No people. Page https://commons.wikimedia.org/wiki/File:Clint_Eastwood_signature_at_Hollywood_Blvd.jpg ,
  file https://upload.wikimedia.org/wikipedia/commons/8/8d/Clint_Eastwood_signature_at_Hollywood_Blvd.jpg , 1600x1200, author
  Ertly (own work, 6 May 2024), CC BY 4.0. Credit on the cover and as the caption's last line: "Photo: Ertly / Wikimedia Commons, CC BY 4.0".
- dl.py: 0 faces. Saved at _work/2026-12-23-hourly-1956/desks/idlynerd/ce_sig.jpg, and I looked at it. Framing: frame_ce_sig/cover_source.png,
  focal [0.41, 0.5], zoom 1.0, 1.125x. The crop keeps "You Made [My] Day", the whole signature and one handprint above the headline;
  "My" is cut at the right edge.
- He never accepted a Hollywood Walk of Fame star, so there is no star photo to use.

## Tag
None. The photo is by a Commons photographer, and there's no brand or studio to tag. No people are tagged.

## Dropped candidates (reviewer ceilings)
- Avengers: Doomsday is now India's No. 2 Hollywood film: G1 BUILD (12). Both lane specs were dropped: v1 failed framing on all 5 @marvel uploads; v2 (the LEGO recreation thumbnail) got a G4 HOLD at 11/14, and main rejected it in the lane.
- King's opening-day pre-sales: G1 KILL (~13 on words, 0 on image; lane-only; tracker figures conflict).
- Lock Upp S2 on Netflix 16 Jan: G1 KILL (~9).
- Not pitched: Slum Dog: 33 Temple Road single; Vanga's post (feud/reaction); Govinda on Alliance S2; Rahman on Sai Abhyankkar.
