# @idlynews handoff: hourly 1956, Wed 16 Dec 2026

**STATUS: READY**: `posts/2026-12-16/idlynews-1956-india-eu-deal/` (version N, signature-independent)
Headline: "India-EU Deal Signing Day: Car Duty to Fall From 110% to 10%"
Format: news carousel (cover + 3 detail slides). Desk 12, reviewer 12 (gates/scores/idlynews.json), post 12/14 (floor).
Tags: none (Unsplash photographer; no brand owner). idly_article false, story_id null: publish with `--no-idly-article`.

## Conditions for main (from the reviewer, binding)
1. **Publish on 16 Dec IST only, before midnight.** The cover says "Signing Day"; after midnight it is stale.
2. **Do not change it to "Signed"** unless two outlets report the signature. As of ~20:50 IST nobody had: every outlet
   (ThePrint/PTI, Deccan Herald, The National, DT Next, ANI 19:39 "ahead of ... inking") still said "to sign". Only
   aggregators (NewsLantern, World Today News) claimed it, and they don't count. Version S (cover "India-EU Trade Deal Signed: Car Duty to Fall
   From 110% to 10%", caption first sentence with SOURCE_A/SOURCE_B placeholders) sits in
   `_work/2026-12-16-hourly-1956/desks/idlynews/versionS/`. It passed G2 on that condition only and was NOT rendered or G4'd
   with the final slide 2. Using it means filling in both links, re-rendering, and a fresh G4.
3. Before publishing, check `queue/approved/` for an @idlynews lane item (learnings [schedule]).

## Candidates and Gate 1
- **A. India-EU FTA signing in Brussels tonight (idly #3415)**: BUILD (conditional on the signature for "Signed"); ceiling 12-13. Built.
- **B. Chinakuri No. 3 colliery blast, Kulti/Asansol (idly #3530 is stale: "57 trapped")**: NO BUILD on the image.
  **FLAG FOR RAHUL: this is the biggest human story of the day** and we couldn't post it honestly. ECL confirmed 18 dead on
  Wed (8 bodies recovered, 10 still underground), about 40 still trapped; 85 Army personnel deployed (Coal Minister G Kishan Reddy);
  Arnold Dix joining; two executives of operator Innovative Mining Projects arrested (Outlook, The Pioneer, The Hans India,
  ANI, Al Jazeera). Blocker: no photo of the actual colliery exists on Commons, ECL, Coal India or PIB, and licensed_wire still has
  no AP key. The only free photo, "Temple in Coal mine, Raniganj India", shows an unrelated opencast mine and was ruled
  misleading. Best predicted score if an honest image existed: 12-13. Setting up AP_MEDIA_API_KEY would unblock stories like this.
- **C. SpiceJet halts scheduled flights until 31 Dec (idly #3499)**: BUILD as fallback, ceiling 12. Not built: A passed first.
  Its Commons image downloads also kept returning HTTP 429.
- Also considered: India-US interim deal (15 Dec, PIB): a day older, and the only honest image would show people (no lane).
  Gukesh losing the world chess title to Sindarov: a sports result built around people, and learnings say those got 0.

## Gate outcomes
- G1: BUILD A (conditional), C fallback, B NO BUILD (image).
- G3: PASS with FIX: focal x 0.5 -> 0.35 (curved Berlaymont roofline in, six flags above the headline). Applied.
- G2: PASS except "Signed" (hard condition: needs 2 outlet links).
- G2r2 (version N): caption PASS; cover FIX (no news peg) -> "India-EU Deal Signing Day: ...". Applied.
- G4: FIX, scored 11 (send 1): slide 2 bullets -> garments 12% EU duty to zero, marine up to 26% cut. Verified myself and applied.
- G4r2: **PASS 12** (hook 2, read 2, send 2, keep 1, reply 1, original 2, alone 2).

## Facts main must re-check (links)
- Modi in Brussels for the signing on 16 Dec: ThePrint/PTI https://theprint.in/economy/india-eu-set-to-sign-landmark-fta-later-today-an-explainer/3128128/ ;
  Deccan Herald https://www.deccanherald.com/india/pm-modi-in-brussels-to-sign-historic-india-eu-free-trade-pact-4256318
- 90.7% of India's exports (70.4% of lines) duty-free on day one: Commerce Ministry factsheet
  https://www.commerce.gov.in/wp-content/uploads/2026/01/Factsheet-on-India-EU-trade-deal-27.1.2026.pdf ; ThePrint/PTI (above)
- Over $33 billion of labour-intensive exports: The Statesman https://www.thestatesman.com/business/india-eu-fta-to-eliminate-tariffs-on-usd-33-billion-exports-boost-services-trade-commerce-ministry-1503547278.html ;
  Business Today https://www.businesstoday.in/india/story/india-eu-fta-gives-big-boost-to-domestic-exports-job-creation-513097-2026-01-27
- Textiles/apparel 12%, marine 26%, removed on day one: ThePrint https://theprint.in/diplomacy/wines-gems-surgical-equipment-set-to-get-cheaper-the-big-gains-for-india-eu-from-historic-fta/2837731 ;
  Reuters https://finance.yahoo.com/news/india-textile-exporters-pin-hopes-062135304.html ; ICRA via ANI https://www.tribuneindia.com/news/business/fta-to-boost-indian-textiles-pharma-chemicals-agri-exports-as-eu-remains-key-trade-partner-icra/
- Cars 110% -> as low as 10% gradually within quotas; wine 150% -> 75% -> 20-30%; olive oil to zero; machinery/chemicals/pharma mostly
  eliminated: European Commission (EEAS copy) https://www.eeas.europa.eu/delegations/malawi/eu-and-india-conclude-landmark-free-trade-agreement_en ;
  Euronews https://www.euronews.com/2026/01/27/eu-inks-mother-of-all-deals-with-india-trade-agreement-amid-global-turmoil
- 2027, after European Parliament consent: ThePrint/PTI ("implemented in 2027"); Business Today 10 Dec
  https://www.businesstoday.in/world/story/brussels-greenlights-historic-eu-india-trade-pact-sets-december-16-signing-ceremony-572249-2026-12-10
- Slide 4 arithmetic: 110% x ₹40 lakh = ₹44 lakh; 10% x ₹40 lakh = ₹4 lakh (labelled idly's illustration; quota, phase-down, GST/cess caveats).

## Open risks
- Signing time: schedules put it between ~20:15 and ~22:15 IST (after the Costa joint meeting, per ANI/MEA). If it is postponed
  tonight (unlikely: the EU Council authorised it on 9 Dec), "Signing Day" would be wrong: hold the post.
- The cover image is the European Commission's HQ, not the ceremony venue (not reported). The alt text says so, and the headline doesn't claim it shows the ceremony.
- Quota size (250,000 vs 1 lakh rising) and the exact entry-into-force month are unsettled, so both are kept off the card.
- Score is at the 12 floor; keep and reply can't honestly go higher on this story.
