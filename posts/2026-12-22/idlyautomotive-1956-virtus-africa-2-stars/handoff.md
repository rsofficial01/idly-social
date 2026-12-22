READY posts/2026-12-22/idlyautomotive-1956-virtus-africa-2-stars

Desk: idlyautomotive, 19:56 IST run, Tue 22 Dec 2026. Handed off ~20:16 IST.
Headline (cover): India's Virtus Got 5 Stars. Its Africa Twin Got 2
Format: news carousel, 4 slides (cover + 3 detail). story_id null, idly_article false (related idly.news API #4478).
Slides: 01 cover (Global NCAP side-impact photo of the tested Polo Sedan); 02 "2 VS 6" Standard Airbags: Africa's Polo Sedan vs
India's Virtus; 03 "0.72" Points Apart, Yet Three Stars Apart (idly's maths); 04 "2027" When Global NCAP Expects A Six-Airbag Version.

## Gates
- G1: packet 200729-idlyautomotive-G1.md -> A BUILD (predicted 12-13; conditions: never "same car", label test years, sourced
  "why", attribute 2027, confirm child score); B (RE 350-500cc Nov sales) KILL; C (Innova HyCross Limo) KILL.
- G2G3: packet 201132-idlyautomotive-G2G3.md -> PASS with one copy edit (slide 4 to two bullets, child score off the card;
  optional question tweak). Both applied.
- G4: packet 201354-idlyautomotive-G4.md -> PASS, reviewer 12/14 (hook 2, read 2, send 1, keep 2, reply 1, original 2,
  alone 2), no layout defect. Score file: _work/2026-12-22-hourly-1956/gates/scores/idlyautomotive-1956-virtus-africa-2-stars.json
- checkcopy: CHECKCOPY OK. render: RENDER OK (no overflow, no credit collisions). All 4 JPEGs opened and checked.

## Facts and sources (2+ each)
- South African VW Polo Sedan: 2 stars adult (28.99/34), 4 stars child (37.34/49), Global NCAP Safer Cars for Africa, 21 Dec 2026:
  https://www.globalncap.org/news/omoda-responds-with-six-airbags-as-popular-models-fall-short-on-adult-safety ;
  https://www.globalncap.org/s/VW-Polo-Sedan-factsheet-2026.pdf ;
  https://www.rushlane.com/india-made-vw-virtus-for-africa-scores-2-star-safety-global-ncap-12563741.html ;
  https://www.autox.com/news/car-news/volkswagen-polo-sedan-made-in-india-scores-2-stars-in-african-crash-tests-125291/
- Built in India at the same VW plant as the Virtus, "its equivalent for the Indian market": Global NCAP release + factsheet
  ("Made in India", "Test valid for South Africa"); Rushlane; Autox.
- Two front airbags standard; curtain and side chest airbags optional; side pole test not performed (side head airbags not
  standard): Global NCAP factsheet + release; Rushlane; Autox.
- Virtus sold in India now has six airbags as standard: Global NCAP release; Rushlane (2026).
- Virtus India test 2023: 5 stars adult and child, adult 29.71/34: https://www.globalncap.org/s/VWVirtus-SkodaSlavia-factsheet2023-frch.pdf ;
  https://www.autocarindia.com/car-news/skoda-slavia-vw-virtus-get-5-star-global-ncap-rating-427770 ;
  https://www.rushlane.com/virtus-and-slavia-scored-5-stars-crash-rating-in-gncap-12465762.html
  (Note: the 2023 factsheet lists curtain airbags as optional then; its pole test was run on a curtain-airbag version. The card
  only says today's Virtus "now has six as standard", and never claims the 2023 car had six standard.)
- 0.72 points (29.71 - 28.99) and three stars (5 - 2): idly's maths.
- VW confirmed it stopped making the two-airbag Polo Sedan: Global NCAP release; Autox.
- Six-airbag replacement from 2027 (attributed: Global NCAP "we understand"/"expects"; Autox "could reach"): Global NCAP release; Autox.

## Photo
- Local: _work/2026-12-22-hourly-1956/desks/idlyautomotive/photos/polo-side.jpg (framed copy frame/cover_source.png)
- Source page: Global NCAP press release (21 Dec 2026) "Download the crash test images" -> https://www.globalncap.org/africaresults
  -> https://www.globalncap.org/s/VWPoloSedan-sideimpact-2026.jpg
- Licence: Global NCAP's official crash-test media image issued with its press release; credit "Image: Global NCAP". Not an
  outlet's photo; no watermark (only test-lab markings on car/barrier).
- Size 5184x3456; dl.py ok, faces 0 (crash dummy only), sha256 978fadeb471e7f84.
- Framing: pipeline.framing ok (focal 0.5/0.5, zoom 1.0, upscale 0.39); I set focal [0.354, 0.52], zoom 1.045 so the whole car
  is in frame and the logo sits on the dark wall rather than the light rig. Full-bleed, downscale only (scale 0.41).

## Tag
@globalncap - evidence: Global NCAP's own site (globalncap.org, footer on the release and results pages) links
https://www.instagram.com/globalncap/. (Verified-badge status not checked from here.)

## Dropped
- RE 84.5% of 350-500cc in Nov 2026 (Rushlane): one source secured, November data, known story; reviewer ceiling ~11.
- Innova HyCross Limo Rs 19.99 lakh (#4458): fleet-only, price-led press release, no maker image found; ceiling ~10.
- Triumph Tiger 900/1200 2027 (#4435): narrow buyers, price-led; ~10-11. VinFast patent (#4456), Porsche 718 EV date (#4428),
  Ferrari TP (#4480), Slate (#4470/#4387, US only): weak India stake.
- Christmas special (Year-End Offers): auto ran one on 20 Dec; not stronger than this news story at peak.
