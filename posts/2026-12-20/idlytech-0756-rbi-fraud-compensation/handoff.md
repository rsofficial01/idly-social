READY (reviewer's G4 verdict: PASS 13/14; the desk's own score is in the selfscores folder, not here)

# @idlytech hourly 0756 handoff, Sun 20 Dec 2026

## 1. Story
- RBI's revised rules on fraudulent electronic banking transactions (Amendment Directions of 24 June 2026, for all seven
  bank categories) apply to transactions from 1 Jan 2027. New small-value compensation: a bona fide individual
  (incl. sole proprietor) with a gross loss up to ₹50,000 gets 85% of the net loss or ₹25,000, whichever is less, once in
  a lifetime, if the fraud is reported within five calendar days to the bank AND to NCRP (cybercrime.gov.in) or 1930.
  The bank pays within five calendar days of the claim. The scheme covers frauds occurring up to one year from the
  effective date (RBI para 76U).
- Cover headline: "From 1 January, Digital Fraud Victims Can Claim Up to ₹25,000 Back"
- Format: news carousel, 4 slides (cover; ₹25,000 cap/conditions; ₹8,500 idly's maths; 5 DAYS reporting window).
- story_id null, idly_article false (no idly.news mention). Tag: none (Commons photo by an individual).
- Photo: https://commons.wikimedia.org/wiki/File:Reserve_Bank_of_India,_Mumbai_HQ_in_September_2024.jpg
  (DesiBoy101, CC BY 4.0; 3840 px Commons rendition of the 4000x3000 original; dl.py faces 0; focal [0.38, 0.5], zoom 1.0,
  0.47x downscale). Credit "Photo: DesiBoy101 / Wikimedia Commons, CC BY 4.0" on the cover and as the caption's last line.
  Main had barred DesiBoy101's Bank of Maharashtra photo; this is a different photo (RBI) by the same Commons user,
  chosen by the reviewer at G2G3 r2.

## 2. Gates
| id | outcome | fixes |
|---|---|---|
| 080836-idlytech-G1-r1 | BUILD A (Bank of Maharashtra ₹92.5 crore cyber theft, ceiling 12) | Dropped by main at 08:18 (@idlynews leads with it). Folder moved to desks/idlytech/dropped-bom-folder; one test render had been made before the message arrived |
| 082612-idlytech-G1-r2 | BUILD A (RBI fraud compensation, ceiling 13); B Battery Smart IPO KILL (10); C Google sign-in wall KILL | RBI's own text decides; "digital fraud", not "scam"; maths slide; no funding split; keep slide; no BoM tie; image rules |
| 084642-idlytech-G2G3-r1 | FIX: words pass with 1 change; picture pending | "Report later: no claim under this scheme" (applied); use the thumbnail route |
| 085309-idlytech-G2G3-r2 | FIX (picture): tower shot unrecognisable under logo/headline | switch to RBI HQ Sept 2024 photo, centred on the columned entrance (applied) |
| 090539-idlytech-G2G3-r3 | PASS (picture) | check credit vs "Claim" (12-20 px clear) |
| 090738-idlytech-G4-r1 | PASS 13 (hook 2, read 2, send 2, keep 2, reply 1, original 2, alone 2) | none |
Main's fix (about 08:38) on the one-year line: kept, because RBI para 76U ("payable for losses incurred on fraudulent
EBTs occurring up to one year from the effective date") and Business Today ("effective for one year") both say so;
wording now follows RBI.

## 3. Facts main must re-check (2 URLs each)
- Directions of 24 Jun 2026 apply to transactions from 1 Jan 2027:
  https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=63011 ;
  https://inc42.com/buzz/rbis-digital-fraud-compensation-rules-victims-to-get-up-to-₹25000/
- 85% of net loss or ₹25,000, whichever less; gross loss up to ₹50,000; once in a lifetime:
  https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=13543&Mode=0 (para 76T) ;
  https://www.businesstoday.in/personal-finance/news/story/rbis-new-digital-fraud-compensation-rules-from-january-2027-how-victims-can-recover-up-to-rs25000-539435-2026-06-26
- Report within five calendar days to the bank AND NCRP/1930: RBI para 76T (Id=13543) ;
  https://thefederal.com/category/personal-finance/rbi-digital-fraud-rules-2027-who-can-claim-compensation-and-who-cant-249168
- Frauds up to one year from the effective date: RBI para 76U (Id=13543) ; Business Today (above)
- idly's maths: 0.85 x 10,000 = 8,500; 0.85 x (20,000 - 5,000) = 12,750 (Business Today's own example);
  0.85 x 40,000 = 34,000 -> cap 25,000; cap point 25,000 / 0.85 = ₹29,412; ₹60,000 gross is over the ₹50,000 limit.

## 4. Notes for main
- Same RBI directions as our 18 Dec SMS-alert post (different provision; reviewer: not a repeat; new image).
- Not tied to Bank of Maharashtra anywhere (those were corporate/government accounts, outside this scheme).
- The Federal's claim that SFB/Payments Bank/RRB customers are excluded is contradicted by RBI (separate directions per
  category; the Payments Banks text carries the same para 33T), so no exclusions appear on the card.
- Commons upload.wikimedia.org returned HTTP 429 from about 08:05 to 09:04; the photo came via Commons' own 3840 px rendition.
- Auto mode blocked one step: fetching the India Today and TOI pages with curl (after WebFetch could not reach them) for
  the dropped BoM story. Not retried another way.
