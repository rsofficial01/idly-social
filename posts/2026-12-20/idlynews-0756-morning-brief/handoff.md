# Handoff: @idlynews Morning Brief, Sun 20 Dec 2026 (run 0756)

**READY at 12/14** (reviewer 12 = desk 12; the lower score on each check is 2-2-1-1-2-2-2). Folder:
posts/2026-12-20/idlynews-0756-morning-brief/. The reviewer's score is in reviewer-score.json here. The desk's own score is
only in the run's selfscores folder. **Late:** the brief was due 08:00 and G4 passed at 08:18 IST.

## CROSS-DESK CLASH (main decides)
@idlytech also got BUILD (08:08) on the same Bank of Maharashtra story, and its first-choice cover was the **same Commons
file** (File:Bank_of_Maharashtra_Pune_Main_branch.jpg). Two idly pages must not share a cover image. This post uses it
(bom_main.jpg, sha256 0836941c...). Main decides whether both pages run the story and which one keeps this photo. The other
Commons photo of the building, File:Bank_of_maharastra_lokamandgal.JPG (Gauravyawalkar.2012, CC BY-SA 3.0, 4320x3240),
returned HTTP 429 from 08:08 to about 08:20 and has not been downloaded or viewed.

## 1. Post
- Format: special (Morning Brief, house format of 17-19 Dec). The cover is the lead's place, followed by five detail slides,
  one per story.
- Cover headline: "Alleged ₹92.5 Crore Cyber Fraud at Bank of Maharashtra; BCCI Among Accounts Hit" (3 lines, 72 px)
- Slides: 2 "₹92.54 CR" (Alleged Bank of Maharashtra Cyber Fraud, per Pune Police) / 3 "1980" (Court Orders FIR Over Sonia
  Gandhi's Alleged 1980 Voter Entry) / 4 "1 PAISA" (GRT's Lowest Bid per Gold Coin for Tamil Nadu Brides, idly's maths)
  / 5 "273*" (Gill-Kohli Stand as India Win Series 2-1 vs Sri Lanka) / 6 "11 POLLS" (No New UN Chief Yet; a Caretaker Is
  Expected).
- story_id null (the brief carries five stories; the lead is also idly #4159, but no idly.news line is used); tags none.
- Caption is 2,118 characters, has one "?", 5 hashtags, and its last line is the cover credit.

## 2. Gates
| Gate | Outcome | Fixes |
|---|---|---|
| G1 (081011-idlynews-G1-r1) | BUILD lead A (Bank of Maharashtra), ceiling 13. B (ODI) and C (Sonia FIR) killed as leads: one has no subject image, the other has no compliant image. Both kept as items. | 9 fixes, all applied: cross-desk clash flagged; cover kept to 14 words or fewer with "alleged"; ₹88 crore / ₹3.5 crore split used as "among them" and never summed; corporate/government accounts per police, plus the bank's own wording; UN wording "expected", not "from 1 January"; Annan Seer fee excludes gold, 60,000 brides, "idly's maths"; Sonia: "orders", 22 Dec, reply on the slide; cricket details. |
| G2G3 (081525-idlynews-G2G3-r1) | FIX; picture PASS | Slide 3 sources now read Bar & Bench, ThePrint (PTI), The Tribune; Jairam Ramesh named; caption attribution fixed; the Priyanka quote is dropped (The Week was its only source); slide 6 label cut to 9 words. |
| G2G3 (081711-idlynews-G2G3-r2) | PASS | The new 3-line cover headline was accepted. The first version ran to 4 lines and overflowed. |
| G4 (081750-idlynews-G4-r1) | PASS 12 (2,2,1,1,2,2,2) | None. |

## 3. Facts main must re-check
1. ₹92.54 crore (police estimate), 14-17 Dec, corporate customer alerted, Pune cyber police FIR:
   https://www.businesstoday.in/india/story/bcci-maha-govt-lose-rs92-crore-in-4-days-what-bank-of-maharashtra-hacking-exposes-on-backend-security-574548-2026-12-20
   https://english.zeenews.com/india/article-bcci-account-bank-of-maharashtra-rs-92-crore-cyber-fraud-pune-police-investigation-3165272
   (+ Aaj Tak https://www.aajtak.in/india/news/story/bank-of-maharashtra-cyber-fraud-bcci-corporate-accounts-hit-rs-92-crore-stolen-ntc-vhrw-rpti-2726248-2026-12-20)
2. ₹88 crore from the CM Gram Sadak Yojana account and ₹3.5 crore from the BCCI's (per police):
   https://www.thedailyjagran.com/india/news/bank-of-maharashtra-accounts-of-bcci-cm-gram-sadak-yojna-targeted-in-cyberattack-rs-92-crore-siphoned-off-10340585 (PTI)
   + Business Today above.
3. Bank's 19 Dec exchange filing: "cyber security incident", "expected not to have a material impact", no loss figure:
   https://dailypioneer.com/business-and-finance/bank-of-maharashtra-reports-cybersecurity-incident-says-operations-unlikely-to-be-affected
   https://www.indiatoday.in/business/story/bank-of-maharashtra-cyber-security-incident-breach-assessment-remedial-measures-3064975-2026-12-19
4. Sonia Gandhi: court ordered an FIR on 19 Dec, compliance report due 22 Dec, Jairam Ramesh "sheer political vendetta":
   https://www.barandbench.com/news/delhi-court-orders-fir-on-complaint-that-sonia-gandhis-name-was-included-in-voters-roll-before-she-became-citizen
   https://theprint.in/india/act-of-sheer-political-vendetta-by-pm-hm-duo-cong-after-delhi-court-orders-fir-against-sonia/3131212/
   (Registration itself is reported by The Week and ThePrint/PTI but not confirmed by The Tribune. The post says "orders".)
5. Annan Seer: GRT lowest bidder at 1 paisa per coin excluding gold; Titan and Malabar quoted over ₹1,000 a coin:
   https://theprint.in/india/grt-wins-tns-annan-seer-thittam-scheme-tender-quotes-1-paisa-per-8g-gold-coin-for-non-gold-expenses/3131300/
   https://www.dtnext.in/news/tamilnadu/grt-jewellers-wins-top-spot-in-annan-seer-tender-with-one-paisa-quote
   (A PTI version reportedly gives Titan ₹1,161 and Malabar ₹1,824. Hence "over ₹1,000".)
Also: ODI result (https://www.dtnext.in/news/sports/kohli-gill-tons-steer-india-to-2-1-series-clinching-win-vs-sri-lanka, PTI;
NDTV Sports/TOI via idly #4143); UN (https://www.aljazeera.com/news/2026/12/19/un-set-for-caretaker-leader-heres-what-we-know;
https://www.dtnext.in/news/world/un-security-council-agrees-to-senior-un-official-as-caretaker-after-failing-to-pick-new-leader, AP).
Re-check before publishing: whether the Council has formalised Pollard (due Monday), and whether police have since
confirmed the Sonia Gandhi FIR as registered.

## 4. Image
- https://commons.wikimedia.org/wiki/File:Bank_of_Maharashtra_Pune_Main_branch.jpg, by DesiBoy101 (own work, 2 June 2023),
  CC BY 4.0, 3998x2248. Downloaded with dl.py (faces 0) to _work/2026-12-20-hourly-0756/desks/idlynews/bom_main.jpg.
  It shows the bank's Pune Main branch building, signboard in Devanagari and English. The Commons category lists it at
  Lokmangal, Shivajinagar, the Pune head office. Framing gave frame_1/cover_source.png, focal 0.5/0.5, zoom 1.0, scale 0.6
  (a downscale). I set focal [0.56, 0.5]. Credit: "Photo: DesiBoy101 / Wikimedia Commons, CC BY 4.0".

## 5. Baseline and left out
- `baseline check` was run on the Annan Seer item and on the caption file: no STOP. It uses the verified promise item:
  ₹2.5 lakh cap against ₹5 lakh promised, ₹812 crore, 60,000 coins.
  **To log after publishing** (main): the Annan Seer tender result (GRT L1, 19 Dec). New today but not used: M.A. Siddique is
  named to succeed Chief Secretary M. Sai Kumar on 1 March 2027 (OSD post until 28 Feb). Sai Kumar declined a further
  three-month extension (ThePrint https://theprint.in/india/governance/ma-siddique-tamil-nadu-chief-secretary/3131244/ ;
  DT Next https://www.dtnext.in/news/tamilnadu/public-finance-expert-iitian-siddique-to-steer-tn-bureaucracy-as-next-chief-secretary).
  This settles the 28 Feb 2027 watch item. `baseline due` found nothing new on the Speaker's ruling on the six MLAs or the
  Anbil Mahesh case.
- Left out:
  - Houthi and Saudi strikes (#4144) and France protests (#4132): weaker world stories.
  - SC stay in Diageo v SBI over Mallya's UBL shares.
  - Gujarat ATS plot: centred on a designated group.
  - Umar Khalid interim bail.
  - Bank of India's Kenya app filing: only one source found.
  - Business Today's "portal loopholes" method: not used.
