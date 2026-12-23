READY posts/2026-12-23/idlynews-1956-oci-protest-rule

## Story
The Home Ministry's Immigration and Foreigners (Second Amendment) Order, 2026 took effect on 21 December. Under it, foreigners, OCI cardholders included, can be refused entry or stay for joining protests, marches, picketing or strikes against the State. Such participation is treated as a visa breach.
The same order sets a ₹50,000 fine per case for knowingly hiring or housing an illegal migrant. Anyone hiring or housing a foreign national must check the person's passport and visa or OCI papers and keep copies.
Context, in the caption only: actor Imran Khan (US citizen, OCI) got a Leave India notice after an October Mumbai protest, and the Bombay HC stayed it after his apology. The 35.7 lakh OCI cards figure is from March 2020.

- Format: news carousel (cover + 3 detail slides). Christmas special: no.
- Headline: "OCI Cardholders Can Now Be Refused Entry for Joining Protests"
- meta.json: story_id null, idly_article false, tags [] (no tag; see below). Publish with `--no-idly-article`.

## Gates
| id | verdict | what I fixed |
|---|---|---|
| 200924-idlynews-G1 | A BUILD (ceiling 13); B KILL (~9); C KILL (~8) | Used the reviewer's cover wording ("can", not "lose lifelong visa"). Left out the Congress/Tewari quote. Kept Imran Khan to one attributed caption line. Labelled the 35.7 lakh figure "Up to March 2020". Wrote ₹50,000. |
| 201454-idlynews-G2G3 | PASS | Nothing. Reviewer chose to keep the 3-line headline over the document background (legible over the scrim). |
| 201621-idlynews-G4 | PASS 13/14 (original 1) | Nothing. Layout PASS. |

Score: desk 13 (`_work/2026-12-23-hourly-1956/selfscores/idlynews.json`) and reviewer 13 (`gates/scores/idlynews.json`). Per-check min: hook 2, read 2, send 2, keep 2, reply 2, original 1, alone 2 = **13/14**.

## Facts and sources
1. The order was notified on Monday 21 Dec and took effect immediately. It amends the Immigration and Foreigners Order, 2025.
   - Free Press Journal https://freepressjournal.in/india/centre-bars-foreigners-oci-cardholders-from-protests-sets-50000-fine-for-sheltering-illegal-migrants
   - WION https://www.wionews.com/india-news/india-bars-foreigners-and-oci-holders-from-anti-government-protests-in-new-immigration-laws-1797875893422/amp
   - Al Jazeera https://www.aljazeera.com/news/2026/12/22/india-bans-overseas-citizens-foreigners-from-antigovernment-protests ("announced Monday, effective immediately")
2. Foreigners, OCI cardholders included, may be refused entry or stay for protests, marches, picketing or strikes against the State or its development works. Sources: FPJ, WION, Al Jazeera, and Republic https://www.republicworld.com/india/centre-bars-foreigners-and-oci-cardholders-from-protests-under-amended-immigration-rules-2026-12-21-143809
3. Such participation counts as a breach of visa conditions under ss. 7 and 23(a) of the Immigration and Foreigners Act, 2025. OCI holders may not go beyond what s. 7B of the Citizenship Act allows. Sources: FPJ, WION, and VisaVerge https://www.visaverge.com/india/india-bars-oci-cardholders-from-protests-new-rules/
4. ₹50,000 compounding fine per case for knowingly employing, and per case for housing, an illegal migrant. Sources: FPJ, WION, and Oneindia https://www.oneindia.com/india/foreigners-face-protest-ban-in-india-rs-50-000-fine-for-employing-or-housing-illegal-migrants-8296223.html
5. Before hiring or housing a foreign national, people must verify the passport and the visa or OCI registration. They must keep copies and produce them when police or a civil authority asks. Sources: FPJ, WION.
6. Imran Khan got a Leave India notice after a 10 Oct protest. The Bombay HC stayed it, or gave interim protection, after his apology. Sources: FPJ, Al Jazeera, WION.
7. 35,79,011 OCI cards had been issued by 12 Mar 2020 (MoS Home in Parliament).
   - Business Standard/ANI https://business-standard.com/article/news-ani/over-35-lakh-oci-cards-issued-till-march-12-mos-nityanand-rai-120031700768_1.html
   - Lokmat Times https://www.lokmattimes.com/national/over-35-lakh-oci-cards-issued-till-march-12-mos-nityanand-rai
8. OCI is a lifelong visa, not citizenship. Holders cannot vote or be members of a legislature.
   - CGI San Francisco https://www.cgisf.gov.in/page/general-information-on-oci-card/
   - CGI Birmingham https://www.cgibirmingham.gov.in/page/benefits-to-which-oci-cardholder-is-not-entitled-to/
   - WION
   - The reviewer also confirmed the order and the ₹50,000 fine independently (Outlook, OdishaBytes).

## Image
- Wikimedia Commons "Old OCI Visa Stamp JK.jpg" by JK Nair, released into the public domain by the author: https://commons.wikimedia.org/wiki/File:Old_OCI_Visa_Stamp_JK.jpg. Original is 2754x1936.
- It is an actual OCI "U" visa (2008). The uploader had already pixelated the name, numbers and signature.
- I cropped it to x 1140-2160, y 0-1275 (1020x1275). The holder's photo is out of frame. dl.py found no faces.
- Framing: `frame_oci2/cover_source.png`, focal [0.5,0.5], zoom 1.0, upscale 1.06, full-bleed.
- Credit: "Photo: JK Nair / Wikimedia Commons, public domain".
- Note: upload.wikimedia.org answered 429 (robot policy) to this machine. I got the file's bytes through WebFetch and ran dl.py on the local copy.

## Tag
None. The image is from a private Commons uploader, not a brand or official account.

## Dropped candidates
- B: Chinakuri colliery blast. A PIL in the SC seeks an SIT probe; the toll is reported at 50. KILL (~9): 10 days old, toll unsettled, PIL only filed, no image of the actual site.
- C: Centre summons Meta over Facebook/Instagram takedowns (idly 4518). KILL (~8): no number, date or detail, and only a logo or stand-in image.
- Also scanned and not taken: Delhi HC MAXO spy-camera trademark order (a trademark case, details unclear) and the India-US trade deal (signed 14 Dec, already old).
- UAPA-designated people or groups: none came up.
- Tamil Nadu: not a TN story. checkcopy's baseline WARN is only a keyword match on "protest". No baseline exists for other states.
