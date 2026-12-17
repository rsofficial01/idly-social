# Handoff: @idlyhype, 17 Dec 2026, 07:56 IST run (peak)

**Folder:** posts/2026-12-17/idlyhype-0756-nikeskims-india/ (01.jpg-04.jpg, render_report.json, post.json, caption.txt, alt.txt, meta.json, self-score.json)

**Story:** NikeSKIMS, the joint women's activewear brand from Nike and SKIMS, launches in India today (17 Dec). At first it is sold only on Nike.in and at Nike's Delhi store at Select Citywalk, Saket, with wider availability from the Spring 2027 season. idly's maths: 447 days after the US launch (26 Sep 2025). Slide 4 adds that SKIMS' own Mumbai pop-up (Jio World Drive, BKC; Reliance Brands) opened on 12 Dec.

**Cover headline:** NikeSKIMS Reaches India 447 Days After the US, at One Delhi Store and Nike.in

**Format:** news carousel (cover + 3 detail slides): 17 DEC Where to Buy NikeSKIMS in India / 447 DAYS How Long India Waited for NikeSKIMS (idly's maths) / 12 DEC SKIMS' Own Mumbai Pop-Up Opened First

**Tags:** @nike (image owner). Evidence: nike.com homepage HTML links instagram.com/nike/ (checked 17 Dec, ~08:05 IST).

## Gates
| gate | id | outcome |
|---|---|---|
| G1 angle | idlyhype-G1-r1 | BUILD #1 (NikeSKIMS India), ceiling 12-13. Fixes: no converted foreign prices; launch-gap maths instead; cover precise, no "Finally"; product must be confirmed on nike.in. #2 Indian Sneaker Festival and #3 Christmas gift guide: NO BUILD |
| G2G3 words + picture | idlyhype-G2G3-r1 | Words PASS with 1 FIX (pop-up was 12 Dec, not "this week": fixed). Picture: conditional PASS (Rift Mesh not confirmed in India range; copy and alt must not say it is sold in India) |
| G4 finished card | idlyhype-G4-r1 | PASS 12/14 (hook 1); optional hook route taken |
| G4 finished card | idlyhype-G4-r2 | **PASS 13/14** (hook 2, read 2, send 2, keep 2, reply 1, original 2, alone 2) |

**Scores:** desk 13/14 (hook 2, read 2, send 2, keep 2, reply 1, original 2, alone 2); reviewer G4 13/14 (same per check). Post score (per-check minimum) = **13/14**.

## Facts main must re-check (each with 2 URLs)
1. NikeSKIMS on sale in India from 17 Dec, on Nike.in and at Nike Delhi Select City; footwear, apparel, accessories; core styles + latest-season pieces; wider from Spring 2027 season.
   - https://www.afaqs.com/news/mktg/nikeskims-makes-india-debut-brings-nike-and-skims-together-in-activewear-12914410
   - https://www.localsamosa.com/news/nikeskims-12915745 (also https://smestreet.in/sectors/nike-skims-launches-india-december-17-12911921 for "Spring 2027 season onwards", https://www.socialsamosa.com/industry-updates/nike-and-skims-joint-activewear-brand-nikeskims-india-12913600)
2. "Nike Delhi Select City" = Nike's store at Select City Walk Mall, Saket, New Delhi.
   - https://www.nike.com/in/retail/s/nike-select-city (store locator; JS page, confirmed via search snippet: S-36-38, 2nd floor, Select City Walk Mall, Saket, 110017)
   - https://in.fashionnetwork.com/news/Nike-relaunches-Select-Citywalk-store-in-New-Delhi,1462242.html
3. US launch 26 Sep 2025 (447 days before 17 Dec 2026; checked with Python date arithmetic).
   - https://about.nike.com/en-GB/newsroom/releases/nikeskims-unveils-bold-vision-with-first-collection-inspired-by-the-strength-of-women-athletes ("available on 26 September")
   - https://sgbonline.com/nikeskims-expands-into-india-as-international-rollout-continues/ ("Launched September 2025")
4. Europe and Middle East from 5 Feb 2026.
   - https://about.nike.com/en-GB/newsroom/releases/nikeskims-debuts-first-head-to-toe-system-of-dress-with-the-spring-26-collection
   - https://sgbonline.com/nikeskims-expands-into-india-as-international-rollout-continues/
5. SKIMS pop-up: opened 12 Dec, Jio World Drive, BKC, Mumbai, daily 11 am-10 pm, underwear/loungewear/shapewear, with Reliance Brands; permanent stores at Jio World Drive and DLF Promenade, Delhi, in H2 2027.
   - https://www.imagesbof.in/skims-makes-its-india-debut-with-jio-world-drive-pop-up-plans-permanent-stores-in-2027/
   - https://fashionvaluechain.com/skims-opens-first-india-pop-up-at-jio-world-drive/ (also https://www.indianretailer.com/news/skims-opens-first-india-store-jio-world-drive-mumbai)

## Image provenance
- Nike newsroom, "NikeSKIMS Adds New Gym Essentials and Footwear to Its Spring '26 Collection" (9 Mar 2026): https://about.nike.com/en/newsroom/releases/nikeskims-adds-gym-essentials-to-spring-26-collection
- Image: https://nmp.about.nike.com/about/prod/a8a23664-f1a0-4c7a-9478-3f1dc1aa8269/sp26-2-nikeskims-riftmesh-1.jpg (1920 px rendition, original 2538x3200), downloaded with dl.py: 1920x2421, faces=0, sha256 ff379bc71a8c1387; viewed, no person, no watermark.
- NikeSKIMS Rift Mesh (Light Bone) pair, studio product shot. Credit: Image: Nike. Framing: frame_1/cover_source.png, focal 0.5/0.5, zoom 1.0, upscale 0.56 (no enlargement).

## Open risks (main, before publishing)
1. **Re-check nike.in for NikeSKIMS.** At 08:15-08:20 IST nike.in had no NikeSKIMS listing (home, women's new arrivals, shoes, clothing, sports bras; no SKIMS brand filter). The Rift Mesh on the cover is NOT confirmed in the India range. The copy and alt never say it is sold in India. If NikeSKIMS is live and the Rift Mesh is not listed, swap the cover to a newsroom product shot of a listed item (same headline). curl to nike.in returns 403 (Akamai); WebFetch reads it.
2. **Caption line "Nike.in had not listed NikeSKIMS products or prices by 08:15 IST."** If nike.in is live by publishing time, change or delete this line. (If India ₹ prices are live and in 2 sources, they could go on a slide, but that needs a new G2 + G4.)
3. Store name: press says "Nike Delhi Select City"; the card says "Nike Delhi, Select Citywalk, Saket" (the mall's name, per Nike's store locator). CNBC-TV18's X post also says Select Citywalk (not fetchable).
4. The SKIMS Mumbai pop-up reports list only SKIMS underwear, loungewear and shapewear; none says it carries NikeSKIMS. Hence "Starting with/at One Delhi Store and Nike.in" wording follows the Nike launch statement. SKIMS also ships to India from skims.com/en-in in ₹ (e.g. Rift Mesh ₹18,900 seen today; single source, not used).
5. SKIMS is co-founded by Kim Kardashian; no person is named or pictured anywhere (reviewer G1 instruction).
6. Do not run alongside another NikeSKIMS/SKIMS post on any page within 2 h.

## Dropped candidates
- Nike Air Foamposite Pro "Dr. Doom" (Hypebeast/Complex lead, 18 Dec, $240): excluded by brief (no second Doomsday merch post today).
- Homerun x Nike Air Trainer SC Low, Lil Uzi Vert x Vans, Lil Yachty AF1 Mid, Supreme x Gucci poster rumours (Hypebeast/Complex last 24 h): no India release or retailer found; the Gucci one is a rumour.
- Indian Sneaker Festival, Gurugram 19-20 Dec: G1 NO BUILD (ceiling 11): no crowd-free venue image, lineup is November news, ticket price unverified.
- Christmas Gift Guide (Steve Madden x Gully Labs Interlude ₹10,999-₹11,999 + Indian labels): G1 NO BUILD (ceiling 10-11): collab a week old, gift guides got 0, 2-source price checks would not fit. Christmas window still 0 of 4 used on @idlyhype.
- Air Jordan 4 "Pink Thunder" (19 Dec, $220): no Indian retailer or ₹ price found.
