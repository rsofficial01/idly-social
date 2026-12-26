# Handoff: @idlytech 07:56, five Indian banks flagged cyber incidents in 11 days

## The story in 5 lines
1. idly's count: five Indian banks flagged cyber incidents from 14 to 24 Dec 2026 (Kotak 14 Dec, Bank of Maharashtra 19 Dec, Punjab & Sind 22 Dec, Bank of India and CSB 24 Dec). Indian Bank excluded: its own statement calls its 23 Dec outage precautionary security maintenance.
2. Outcomes: Kotak and Punjab & Sind found no financial loss so far; Pune Police allege ₹92.54 crore siphoned through Bank of Maharashtra (14-17 Dec), most since returned (state scheme account and BCCI's ₹3.92 crore credited back); CSB found unauthorised transactions in some customer accounts (no count or amount); Bank of India paused transfers, new payees and QR payments on internet/mobile banking with no restart date given.
3. Abroad, central banks now tell households to prepare: RBNZ (11 Dec) accounts at two banks; Bank of Canada's Tiff Macklem (15 Dec) keep some cash at home; ECB supervisor Anneli Tuominen (21 Dec) "a limited amount of cash at home"; banks reported 90 cyber incidents to the ECB in 2026, double 2025.
4. In India, money taken without consent can be reported on the 1930 helpline (24 hours) or at cybercrime.gov.in.
5. Bank branches are shut Sat 26 Dec (4th Saturday) and Sun 27 Dec; they reopen Mon 28 Dec.

## Slides
1. Cover: "5 Indian Banks Flagged Cyber Incidents in 11 Days" on a Kotak Mahindra Bank ATM, Shyambazar, Kolkata (Commons, Indrajit Das, CC BY-SA 4.0).
2. 14-24 DEC / Five Indian Banks Flagged Cyber Incidents: Kotak 14 Dec, Punjab & Sind 22 Dec: no loss; Bank of Maharashtra: police allege ₹92.54 crore siphoned; most returned; 24 Dec: CSB unauthorised debits; Bank of India pauses transfers. (idly's count. Sources: Business Standard, Business Today, Inc42, Outlook)
3. 90 / Cyber Incidents Banks Reported to Europe's Central Bank: Double 2025's; its supervisor: keep 'a limited amount of cash'; Bank of Canada, 15 Dec: keep some cash at home; New Zealand's central bank: keep accounts at two banks. (Sources: France 24, Le Temps, Bloomberg, interest.co.nz)
4. 1930 / India's Helpline to Report Financial Cyber Fraud: Or file a complaint online at cybercrime.gov.in; Bank branches shut 26-27 Dec; reopen Monday, 28 Dec. (Sources: Kerala Police, Mumbai Police, RBI holiday list via Angel One)

## Gates
| gate | packet id | verdict | fixes |
|---|---|---|---|
| G1 | 081004-idlytech-G1 | BUILD A (bank wave), ceiling 13; KILL B (22 tech IPOs, ~10), KILL C (Christmas year-end sale prices, ~10) | drop Indian Bank (count 5, not 6); credible second sources per bank; drop ECB-vs-India comparison (keep 90 as attributed fact); RBNZ second source; 1930 + cybercrime.gov.in on a slide; cover a Kotak/P&S/CSB branch or ATM, not rupee cash, not Indian Bank, not BoI |
| G2G3 | 081831-idlytech-G2G3 | FIX (3 copy fixes); photo PASS | slide 3 spells out Europe's Central Bank and attributes the cash line to its supervisor; slide 4 branch dates stand alone; caption "New Zealand's central bank". Reviewer's suggested wordings were 12 words, so trimmed to the 10-word limit; slide 2 bullet 1 trimmed to 10 words after render.py refused 11 |
| G4 | 082257-idlytech-G4 | PASS 13 (hook 2, read 2, send 2, keep 2, reply 1, original 2, alone 2) | none |
| G4 | 082716-idlytech-G4 | HOLD (one fact) | after main's spot-check (BoM money credited back): slide 2 "since restored" read as the full ₹92.54 crore; only Outlook's lead says full, Upstox itemises ₹86.14 + ₹3.92 = ₹90.06 crore. Caption wording (department and BCCI attributed) accepted |
| G4 | 082817-idlytech-G4 | PASS 13 (same score) | slide 2 bullet 2 → "Bank of Maharashtra: police allege ₹92.54 crore siphoned; most returned"; caption adds the attributed reversal (Outlook, Upstox), Outlook in Sources, trims to 2,194 chars |

Self-score 13 (same per check). Per-check MIN = 13.

## Facts and sources (every fact 2+ sources)
- Kotak, 14 Dec: "suspicious activity in parts of its cloud infrastructure"; net banking, apps, UPI down ~19 h (10.30 pm Sun 13 Dec to after 5.30 pm Mon 14 Dec); "no customer data compromise or financial loss has been identified":
  https://www.businesstoday.in/industry/banks/story/hours-of-disruption-failed-upi-payments-what-went-wrong-at-kotak-bank-573241-2026-12-14 ;
  https://www.dtnext.in/news/business/suspicious-cloud-activity-causes-19-hour-kotak-outage ;
  https://inc42.com/buzz/kotak-mahindra-bank-outage-hits-upi-payments-digital-banking/
- Bank of Maharashtra: exchange filing 19 Dec; Pune Police allege ₹92.54 crore siphoned via 1,113 transactions to accounts in 57 banks, 14-17 Dec:
  https://inc42.com/buzz/now-bank-of-maharashtra-hit-by-a-cybersecurity-breach-begins-assessment/ ;
  https://www.businesstoday.in/markets/stocks/story/punjab-sind-bank-shares-lender-flags-cyber-incident-says-operations-unlikely-to-be-affected-575190-2026-12-23 ;
  https://www.deccanherald.com/india/maharashtra/pune-cyber-fraud-how-hackers-bypassed-banking-safeguards-to-siphon-off-rs-9254-crore-4262601
- Bank of Maharashtra money since credited back: state Rural Development Secretary Chandrakant Pulkundwar says the bank credited back the Mukhya Mantri Gram Sadak Yojana account ("entire defrauded amount is back"); BCCI says its ₹3.92 crore was reversed; Upstox itemises ₹86.14 crore + ₹3.92 crore = ₹90.06 crore of ₹92.54 crore (hence "most returned" on the card):
  https://www.outlookindia.com/national/9254-crore-restored-after-bank-of-maharashtra-cyber-fraud-no-loss-to-bcci ;
  https://upstox.com/news/business-news/latest-updates/bank-of-maharashtra-cyber-fraud-86-14-cr-returned-to-govt-account-bcci-gets-3-92-cr-back/article-205339/
- Punjab & Sind Bank: filing dated 22 Dec, attempted incident, no financial loss to bank or customers so far: Business Today (above);
  https://inc42.com/buzz/now-punjab-sind-bank-reports-attempted-cybersecurity-incident/
- CSB Bank, 24 Dec: unauthorised transactions in certain customer accounts that "may have resulted from a cyber incident"; some services paused, since restored; no count/amount:
  https://www.business-standard.com/industry/banking/csb-bank-detects-unauthorised-transactions-in-suspected-cyber-incident-126122401112_1.html ;
  https://inc42.com/buzz/now-csb-bank-hit-with-a-cyberattack-with-customer-accounts-compromised/
- Bank of India, 24 Dec: fund transfers and beneficiary additions paused on retail internet, retail mobile and corporate internet banking after an incident in its Universal Application transaction flow; QR payments suspended; restore "at the earliest", no date:
  https://www.aninews.in/news/business/bank-of-india-temporarily-suspends-fund-transfer-services-after-suspected-cyber-incident-sbi-life-flags-security-event20261224213739/ ;
  https://www.business-standard.com/amp/companies/news/boi-halts-fund-transfers-after-cyber-scare-sbi-life-flags-security-event-126122500091_1.html ;
  https://www.tribuneindia.com/news/business/bank-of-india-suspends-digital-fund-transfers-after-cyber-alert-sbi-life-spots-suspicious-activity ;
  https://startupfortune.com/bank-of-india-halts-online-fund-transfers-with-no-restart-date/
- RBNZ, 11 Dec: accounts with at least two banking providers; "Maintaining a relationship with a second deposit taker is a sensible precaution" (Scott McKinnon):
  https://www.interest.co.nz/personal-finance/141496/account-2nd-deposit-taker-sensible-precaution-against-threat-cyber-attacks ;
  https://insurancebusinessmag.com/nz/news/cyber/reserve-bank-pulls-website-offline-hours-after-urging-kiwis-to-open-a-second-bank-account-600748.aspx
- Bank of Canada governor Tiff Macklem, 15 Dec, Vancouver: keep some cash on hand; "There are going to be outages":
  https://news.bgov.com/privacy-and-data-security/bank-of-canada-chief-urges-cash-holdings-amid-cyber-attack-risks ;
  https://dailypioneer.com/technology/central-bankers-urge-cash-reserves-as-cyber-risks-threaten-digital-payments
- ECB supervisory board member Anneli Tuominen, 21 Dec: "a limited amount of cash at home"; banks reported 90 cyber incidents to the ECB this year, double 2025:
  https://www.france24.com/en/business/20261221-ecb-warns-people-to-keep-emergency-cash-at-home-as-cyberattacks-surge ;
  https://www.letemps.ch/en/cyber/cybersecurity/european-central-bank-recommends-keeping-cash-at-home-in-case-of-a-banking-outage-as-cyberattacks-mount
- 1930 helpline, 24 hours; cybercrime.gov.in for reporting online crimes incl. financial fraud:
  https://ps.keralapolice.gov.in/ernakulamruralcyber-ps/notifications/National-Cyber-Crime-Reporting-Helpline-No-1930-3338 ;
  https://mumbaipolice.gov.in/initiatives_blog?id=174
- Branches shut Sat 26 Dec (4th Saturday) and Sun 27 Dec, reopen Mon 28 Dec:
  https://www.angelone.in/news/market-updates/bank-holidays-in-december-2026-full-list-of-holidays-across-india ;
  https://www.goodreturns.in/news/bank-holidays-december-2026-mega-holiday-month-sbi-hdfc-icici-banks-17-days-holiday-city-wise-list-1550325.html
- idly's count: 14 Dec to 24 Dec inclusive = 11 days; 5 banks (Indian Bank excluded as above).
- Not used: "8 banks in 3 months" (Amar Ujala 26 Dec, Dainik Jagran English 25 Dec; includes an unverified Bank of Baroda leak claim); Indian Bank; SBI Life's 24 Dec security event (insurer); Canada's "72 hours" figure (weak sourcing); RBI DG Swaminathan J's November remark (one source).

## Image provenance
- Page: https://commons.wikimedia.org/wiki/File:ATM_of_Kotak_in_Shyambazar_01.jpg ; Author: Indrajit Das (own work); Licence: CC BY-SA 4.0; taken 17 May 2020 ("ATM of Kotak in Shyambazar during Lockdown for Corona crisis in Kolkata").
- File: original 4032x3024; used the Commons 1920px rendition (1920x1440, sha256 066cc8f2daf23129). Commons returned HTTP 429 to dl.py's User-Agent, so the thumbnail was fetched with a descriptive UA and dl.py's checks were run on the same file (0 faces in 4 rotations, >= 900 px).
- Opened it: Kotak Mahindra Bank ATM at night, red sign (logo, "kotak", "Kotak Mahindra Bank", Bengali line), empty lit lobby, no people, no watermark.
- Framing: pipeline.framing → _work/2026-12-26-hourly-0756/desks/idlytech/frame/cover_source.png; focal [0.5, 0.5], zoom 1.0, scale 0.94 (no enlargement). No tag (Commons photo, not Kotak's own image).

## Notes for main
- Card and caption do not claim Bank of India's transfers are still paused today; they say it gave no restart date when it paused them. Last check ~08:20 IST: no bank notice or credible report of restoration (one blog cites unsourced 25 Dec restoration claims; BoI's own 25 Dec 1:59 pm X notice still said paused). If BoI restores before posting, slide 2's "pauses transfers" (24 Dec, dated) still holds.
- @idlynews led its 25 Dec brief with Bank of India and ran Bank of Maharashtra on 20 Dec; this card is the five-bank tally plus central-bank advice, with a Kotak cover (not the BoI building).
- checkcopy's TN baseline warning is keyword matches only (police etc.); not a TN story.
- Christmas special: no (year-end sale prices killed at G1, ~10). Tech stays at 2/4.
