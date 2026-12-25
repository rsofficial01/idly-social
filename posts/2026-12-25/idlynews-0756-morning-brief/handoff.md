READY posts/2026-12-25/idlynews-0756-morning-brief | tags none | christmas_special no | G4 packet 081806-idlynews-G4

# Handoff: @idlynews Morning Brief, Friday 25 December 2026

**Condition before publishing (from the reviewer at G2G3 and G4):** check again that Bank of India's net/mobile transfers are still suspended. If the bank has restored them, the cover's "Still Halted" is wrong. Hold the post and tell the desk. At ~08:20 IST no outlet had reported a restoration: HT's report was updated 06:37 IST 25 Dec and still says "until further notice". The bank's own site sits behind a Cloudflare challenge, which the desk did not get past.

## Story
Lead: on 24 Dec Bank of India suspended fund transfers and beneficiary addition on retail and corporate internet banking and on mobile banking, and stopped QR payments. The bank calls it an attempted cyber security incident in which a few customers' credentials may have been compromised. The Omni Neo app is view-only. The bank has given no restoration time and says there is no material impact on domestic operations. All bank branches are shut 25-27 Dec (Christmas, fourth Saturday, Sunday) and reopen Monday 28 Dec. This is the bank's third reported incident in six days (Kenya app 19 Dec, Uganda subsidiary app 21 Dec). Four more lines:
- the Supreme Court stays the demolition of 245 Kolathur houses (TN);
- the Lok Sabha passes three GST Bills (₹10,000 notice floor, ₹5 crore prosecution threshold, arrest powers removed from 1 Apr 2027);
- MT Al Tarf is hit off Oman with 13 Indians aboard (2 missing);
- the Ukraine-Russia 48-hour Christmas ceasefire is largely holding.

## Slides
1. Cover: "Bank of India Transfers Still Halted After Suspected Cyber Incident" (Bank of India main branch, Mumbai)
2. 24 DEC | What Bank of India Has Switched Off
3. 3 DAYS | All Bank Branches Shut Till Monday, 28 December (idly's maths)
4. 3 IN 6 DAYS | Bank of India Cyber Incidents This Month (idly's count)
5. 245 | Chennai's Kolathur: Supreme Court Stays Demolition of Homes
6. ₹10,000 | No GST Notice Below This, Lok Sabha Votes
7. 2 MISSING | Indian Seafarers After Tanker Hit Off Oman
8. 48 HOURS | Ukraine's Christmas Ceasefire Largely Holding, Both Sides Say

Caption: 2,193 chars, one question ("Does anyone in your family bank with Bank of India?"), a Sources line, 5 hashtags, and the credit as the last line. meta: format "brief", story_id null, idly_article false, tags [], christmas_special false.

## Gates
| Gate | Packet id | Verdict | Fixes |
|---|---|---|---|
| G1 | 080737-idlynews-G1 | BUILD A (BoI lead); B Kolathur and C GST killed as leads, kept as lines | Conditions: re-check restoration; use the bank's wording ("suspected/attempted cyber incident"); keep "3 in 6 days", drop "first to hit customers in India" and "5 in 11 days", don't count Indian Bank; frame so the bank's name is in the clear band |
| G2G3 | 081505-idlynews-G2G3 | FIX x2, picture PASS | Slide 3 label changed to "All Bank Branches Shut Till Monday, 28 December". Slide 6 bullet changed to "Bills scrap arrest powers; prosecution only above ₹5 crore". Caption GST line changed to "would ... the Rajya Sabha is next" |
| G4 | 081806-idlynews-G4 | PASS 14 | none |

Score: self 14/14 (in `_work/2026-12-25-hourly-0756/selfscores/`); reviewer 14/14. The per-check minimum is 14/14.

## Facts and sources (each from 2+ sources)
**Bank of India**
- Suspension of fund transfer and beneficiary addition (Retail Internet, Retail Mobile, Corporate Internet Banking), QR payments stopped, Omni Neo view-only, "until further notice", no restoration time, "no material impact" on domestic operations:
  - https://www.hindustantimes.com/india-news/bank-of-india-suspends-digital-services-amid-cyberattack-attempts-sbi-life-reports-incident-101798159425560.html (PTI/ANI, exchange filing)
  - https://www.livemint.com/industry/banking/bank-of-india-suspends-fund-transfers-qr-payments-after-cyber-threat-which-services-are-affected-11798128011427.html (the bank's statement)
  - https://indianexpress.com/article/business/bank-of-india-online-banking-services-suspended-11020093/
  - https://www.thehindu.com/business/banking-cyberattacks-mount-as-boi-csb-bank-report-security-breaches/article71853812.ece
- Bank's wording ("attempted cyber security incident ... credentials of a few customers were suspected to have been compromised"): Livemint (above), HT (above), The Hindu (above).
- Kenya app incident on 19 Dec and Uganda subsidiary app on 21 Dec:
  - https://www.businesstoday.in/industry/banks/story/bank-of-india-flags-another-security-incident-suspends-uganda-mobile-banking-dmz-574842-2026-12-21
  - The Hindu (above)
- CSB Bank unauthorised transactions and SBI Life suspected incident, both 24 Dec:
  - HT (above)
  - The Hindu (above)
  - https://www.thehindu.com/business/sbi-life-flags-suspected-cyber-security-event-blocks-ip-addresses/article71853946.ece
- Punjab & Sind Bank attempted attack on 22 Dec: HT (above); Financial Express "4th bank cyber alert in December" (23 Dec); Economic Times (23 Dec).
- Branches shut 25 Dec (Christmas), 26 Dec (fourth Saturday) and 27 Dec (Sunday), reopening 28 Dec, for all banks including BoI:
  - https://www.rbi.org.in/Scripts/HolidayMatrixDisplay.aspx
  - https://www.livemint.com/money/personal-finance/7-days-left-for-new-year-christmas-brings-3-day-bank-closure-2-more-holidays-in-select-states-next-week-in-december-11798158782433.html
  - Calendar check: the December 2026 Saturdays are the 5th, 12th, 19th and 26th.

**Kolathur (Tamil Nadu)**
- The Special Bench under Justice P.S. Narasimha stayed the Madras HC order to demolish the remaining 245 houses on land "alleged to be encroached" in Bharath Rajiv Gandhi Nagar and ordered no coercive steps. The HC deadline had been 4 Jan; the next hearing is tentatively 8 Feb 2027:
  - https://www.thehindu.com/news/national/demolition-of-encroachments-in-kolathur-supreme-court-stays-madras-high-court-order/article71852083.ece
  - https://www.thenewsminute.com/tamil-nadu/supreme-court-stays-hc-order-to-demolish-245-houses-in-chennais-kolathur
  - TNIE and DT Next carry the same story. idly.news article #4787 covers it too, but the brief is not that article.
- TN baseline: `baseline due` was run (first run after 08:00) and `baseline check` was run on the story and the caption. Exit 0 both times, no STOP. **Gap:** the baseline has no item on the Kolathur eviction or on encroachment evictions in Chennai.

**GST Bills**
- The Lok Sabha passed the three Bills on 24 Dec. They remove arrest powers, raise the prosecution threshold to ₹5 crore and set a ₹10,000 floor for notices, with pending notices below it settled. The CGST changes apply from 1 Apr 2027. They are Money Bills, so the Rajya Sabha is next:
  - https://indianexpress.com/article/india/lok-sabha-passes-3-gst-amendment-bills-officers-arrest-powers-curbed-11020234/
  - https://www.thehindu.com/business/Economy/lok-sabha-passes-gst-law-amendments-to-scrap-arrest-powers-of-tax-officers-raise-prosecution-threshold/article71852529.ece
  - https://www.hindustantimes.com/india-news/ls-passes-gst-law-amendments-to-scrap-arrest-powers-of-tax-officers-raise-prosecution-threshold-101798109925539.html

**MT Al Tarf**
- Hit by a projectile at anchorage off Shinas, Oman, on 24 Dec. 13 Indians aboard: 8 evacuated, 3 injured, 2 missing. The MEA condemned the attack and Omani authorities are searching:
  - https://www.hindustantimes.com/india-news/matter-of-grave-concern-india-condemns-attack-on-oman-bound-tanker-carrying-13-indians-2-missing-101798127501166.html (MEA statement)
  - https://www.aljazeera.com/news/2026/12/24/two-indian-crew-missing-after-tankers-struck-off-oman-coast
  - No report of the two being found as of ~08:20 IST.

**Ukraine**
- The 48-hour, US-brokered ceasefire began at 21:00 GMT Wednesday (02:30 IST Thursday). Both sides say it is largely holding, and each alleges violations. European governments are calling for an extension; the Kremlin says that has not been discussed:
  - https://www.bbc.co.uk/news/articles/cmvggevxrdzno
  - https://www.theguardian.com/world/2026/dec/25/ukraine-war-briefing-russia-has-received-no-other-truce-requests-putin-says-as-first-ceasefire-appears-to-hold

## Image provenance
- File: https://commons.wikimedia.org/wiki/File:Bank_of_India,_Mumbai_main_branch_as_viewed_from_right_side.jpg
- Author: DesiBoy101. Licence: CC BY-SA 4.0. Original size 4000x3000.
- Downloaded with dl.py from Special:FilePath to `_work/2026-12-25-hourly-0756/desks/idlynews/boi_right.jpg` (copied to `cover.jpg`): 3840x2880, faces [], sha256 f3a5752859f03ae2.
- Framing: `frame/cover_source.png`, focal [0.42, 0.5], zoom 1.0, upscale 0.47 (a downscale, no enlargement).
- The photo shows the actual bank building with Hindi and English signage. People at street level are tiny and unidentifiable. No watermark.
- Not used: the left-side view of the same building, because dl.py refused it after detecting a face.
- No tag: Commons photo, not a brand image.
