READY posts/2026-12-24/idlytech-1957-meta-glasses-dutch-ban | reviewer 13/14 | tags metanewsroom | christmas_special no

## Story
Amsterdam District Court interim ruling, Thu 24 Dec 2026: Meta must stop selling its camera glasses in the Netherlands
and may not use Dutch residents' recordings to train AI; the court cited the glasses' discreet design and the "limited
effectiveness" of the LED recording light. Fines €100,000 a day from 18 Jan 2027, up to €10 million (idly: cap reached in
100 days). Meta will appeal. India angle: Ray-Ban Meta Gen 3 starts at ₹44,300 here and still uses an LED to signal
recording; the ruling binds only the Netherlands.

- Format: news carousel (cover + 3 detail slides). idly article #4756 (meta idly_article true, story_id 4756):
  caption ends "Full story on idly.news (link in bio)."
- Score (per-check MIN of desk and reviewer): 13/14 = hook 2, read 2, send 1, keep 2, reply 2, original 2, alone 2.
  Reviewer score file: _work/2026-12-24-hourly-1957/gates/scores/ (this folder's name). Desk self-score:
  _work/2026-12-24-hourly-1957/selfscores/idlytech-1957-meta-glasses-dutch-ban.json.
- Christmas special: no. Not a "price went up" post.
- Tag: metanewsroom (Meta's newsroom page, the image's own source, links instagram.com/metanewsroom). Optional;
  reviewer allowed it.
- Re-check first at publish: Reliance Digital still lists Gen 3 Wayfarer at MRP ₹44,300 (link below).

## Gates
| id | verdict | what I fixed |
|---|---|---|
| 201252-idlytech-G1 | A BUILD (ceiling 13, send 1); B Nothing Phone (4c) KILL ~9; C UPI 0.4% MDR on hold KILL ~10 | Cover names product + court; interim/appeal/Netherlands-only on card; India price re-checked (₹39,900 was the Dec 2025 Gen 2 launch price; now Gen 3 ₹44,300); reasons attributed to NL Times/BBC/DPA/TNW/Investing.com; kept zoom 1.0 (bottom-anchored zoom 1.1 would cut the left temple arm, measured) |
| 202012-idlytech-G2G3 | PASS words + picture; one label change | Slide 4 label to "Ray-Ban Meta Gen 3 Starting Price in India" (the apostrophe form fails render.py's Title Case check) |
| 202205-idlytech-G4 | PASS 13/14, layout PASS | none |

## Facts and sources
1. Interim ruling, Amsterdam District Court, 24 Dec 2026, Meta must stop selling camera glasses in the Netherlands:
   BBC (via Yahoo syndication) https://www.yahoo.com/news/world/articles/sale-meta-smart-glasses-banned-123205791.html ;
   NL Times https://nltimes.nl/2026/12/24/meta-barred-selling-smart-glasses-netherlands-privacy-risks ;
   DPA (via Yahoo) https://www.yahoo.com/news/world/articles/court-bans-sale-meta-smart-134832449.html ;
   The Next Web https://thenextweb.com/news/dutch-court-bans-meta-smart-glasses-sales-netherlands
2. No AI training on Dutch residents' recordings: BBC, NL Times, DPA.
3. €100,000/day from 18 Jan (2027), max €10 million: BBC, NL Times, DPA, Investing.com
   https://finance.yahoo.com/technology/ai/articles/dutch-court-bans-meta-smart-140654495.html (TNW: cap is per order; card gives no total).
4. 100 days: idly arithmetic, 10,000,000 / 100,000.
5. Interim; Meta will appeal: BBC, NL Times, Investing.com.
6. LED "limited effectiveness" / discreet design make secret filming easier: NL Times (quote), Investing.com, TNW.
7. Pairs already owned not affected: TNW, BBC.
8. Ray-Ban Meta Gen 3 from ₹44,300 in India: Meta newsroom 1 Oct 2026
   https://about.fb.com/news/2026/10/announcing-ranveer-singh-as-brand-ambassador-for-ray-ban-and-ray-ban-meta-in-india-along-with-exciting-new-updates-to-our-ai-glasses/ ;
   Reliance Digital listing (read 24 Dec, MRP ₹44,300) https://www.reliancedigital.in/product/ray-ban-meta-gen-3-wayfarer-matte-black-clear-lenses-mufhpy-10638228 ;
   News24 https://news24online.com/tech/ray-ban-meta-gen-3-launched-in-india-price-starts-at-rs-44300-heres-whats-new/934288/
9. Gen 3 signals recording with an LED: Meta newsroom India post (above); TechRadar 23 Sep 2026
   https://www.techradar.com/computing/virtual-reality-augmented-reality/i-tried-metas-new-ray-ban-gen-3-cooler-leaner-smarter-but-privacy-questions-may-linger
10. Sold by Meta, Ray-Ban India and retailers: Meta newsroom India post; Reliance Digital listing.
11. Netherlands only: DPA, Investing.com, BBC.

## Image provenance
- Page: Meta Newsroom, "Ray-Ban Meta (Gen 2) Launch in India" (1 Dec 2025) https://about.fb.com/news/2025/12/ray-ban-meta-gen-2-launch-in-india/
- File: https://about.fb.com/wp-content/uploads/2025/12/20250728_HO25CoreProductOnly_Lemon_Ray-Ban_Meta_WF_Matte_Black_Polar_Gradient_Graphite_Studio_Generic_7680x4320_16x9.jpg
- Meta official press still, credit "Image: Meta". 7680x4320; dl.py faces 0 (downloaded with curl first because the
  15 MB file timed out in dl.py's 60 s limit, then run through dl.py from the local copy). Viewed: black Ray-Ban Meta
  (Gen 2) Wayfarer on a lilac car bonnet, both camera lenses visible, no people.
- Local: _work/2026-12-24-hourly-1957/desks/idlytech/rbm_wf_black.jpg; framing: frame_wf/cover_source.png, focal [0.5, 0.5], zoom 1.0, scale 0.31.

## Dropped candidates
- B. Nothing Phone (4c) India launch 28 Dec (#4725): no price, model-led cover; reviewer about 9.
- C. UPI 0.4% merchant charge still on hold, no new date: strong send for shopkeepers but a non-event hook (deferred since
  October), keep 1, and still no usable cover photo (Commons search API returned nothing again); reviewer about 10.
