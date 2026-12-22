READY posts/2026-12-22/idlytech-1956-ios-27-3-1-update

Desk: idlytech, run 2026-12-22 19:56 IST (evening peak). Story: idly #4454 (CERT-In flags Apple flaws; iOS 27.3.1), not used as an idly.news link (idly_article false, story_id null, caption carries a Sources line).

Headline (cover): Update Your iPhone: Apple Says One Flaw Was Possibly Exploited
Format: news carousel, cover + 3 detail slides (01.jpg-04.jpg, 1080x1350), caption.txt, alt.txt, render_report.json
- 01 cover: Apple Newsroom iPhone 18 Pro (glacier) rear in Clear Case; credit "Image: Apple"
- 02: 3 | Security Flaws Fixed in iOS 27.3.1 (out 21 Dec, 7 days after 27.3; Apple says backup flaw may have been exploited; Apple's "extremely sophisticated attack against specific targeted individuals")
- 03: 27.3.1 | Which Update Your iPhone Needs (iPhone 11 and newer: 27.3.1, all 3 fixes; XS/XS Max/XR: 18.7.13, 1 fix; Settings > General > Software Update > Download and Install)
- 04: 6 | Apple Device Types in CERT-In's High-Risk Advisory (iPhone, iPad, Mac, Apple TV, Apple Watch, Vision Pro; issued 21 Dec, covers iOS/iPadOS before 27.3; risk: running code, reading sensitive data)

## Gates
- G1 `200823-idlytech-G1.md`: A (this story) BUILD; B OpenAI EIM1 "wedding" KILL; C Google Connected Apps India KILL. Conditions: Apple's own risk wording, CERT-In kept distinct from 27.3.1, a "which update" slide, a one-word question, try an iOS 27 screen image first. All applied.
- G2G3 `201410-idlytech-G2G3.md`: PASS with one required edit (slide 2 bullet 3 must stand alone). Fixed before rendering.
- G4 `201620-idlytech-G4.md`: PASS, no layout defect. Reviewer score file: _work/2026-12-22-hourly-1956/gates/scores/idlytech-1956-ios-27-3-1-update.json. Self-score is in _work/2026-12-22-hourly-1956/selfscores/ only.
- checkcopy: CHECKCOPY OK. render.py: RENDER OK (cover 3 lines, scale 0.83, scrim 0.86; no overflow or credit collision). I opened all 4 slides at full size.

## Facts and sources
1. iOS/iPadOS 27.3.1, 21 Dec 2026, iPhone 11 and later, 3 flaws fixed: https://support.apple.com/en-us/150281 ; https://support.apple.com/en-us/100100 ; https://www.bitdefender.com/en-us/blog/hotforsecurity/apple-iphone-zero-day-targeted-attacks-ios-27-3-1 ; https://cyberinsider.com/apple-ios-27-3-1-zero-day-private-relay-ip-leak/ ; https://www.apfelpatient.com/news/ios-27-3-1-macos-27-3-1-updates
2. MobileBackup CVE-2026-145459 "may have been exploited in an extremely sophisticated attack against specific targeted individuals on versions of iOS before iOS 27.3": Apple 150281 (verbatim) ; Bitdefender (same quote) ; CyberInsider ; https://www.telanganatribune.com/cert-in-issues-high-severity-alert-on-apple-devices-users-urged-to-update-immediately/
3. Private Relay IP fix (WebKit CVE-2026-145443): Apple 150281 ; CyberInsider ; https://www.idropnews.com/news/ios-27-3-1-patches-exploited-zero-day-private-relay-leak/272757
4. iOS 18.7.13 for iPhone XS, XS Max, XR, same day, one certificate fix (CVE-2026-114015): https://support.apple.com/en-us/150283 ; Apple 100100 ; Apfelpatient
5. iOS 27.3 on 14 Dec, so 7 days (idly's maths): Apple 100100 ; CyberInsider ("released on December 14") ; idropnews ("last week's release") ; https://hol.org/blog/ios-27-3-1-145459-mobilebackup-exploited
6. Update path: https://support.apple.com/en-in/118575 ; Bitdefender ; The Hans India
7. CERT-In CIAD-2026-0067, 21 Dec 2026, High; iOS/iPadOS before 27.3 (and 26.7.4), macOS/tvOS/watchOS/visionOS/Safari/Xcode; 6 device types; code execution, sensitive data: https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2026-0067 ; https://www.thehansindia.com/tech/beware-iphone-users-cert-in-flags-security-flaws-in-apple-how-to-protect-your-device-1154459 ; https://ianslive.in/apple-iphone-ipad-mac-users-at-risk-as-cert-in-flags-security-flaws--20261222162240

## Photo
- Apple Newsroom press image "Apple-iPhone-18-Pro-Clear-Case-260909" (iPhone 18 Pro, glacier, rear, in Apple's Clear Case), no people, no watermark, no lettering.
- Source page: https://www.apple.com/newsroom/2026/09/apple-debuts-iphone-18-pro-and-iphone-18-pro-max/
- File: https://www.apple.com/newsroom/images/2026/09/apple-debuts-iphone-18-pro-and-iphone-18-pro-max/article/Apple-iPhone-18-Pro-Clear-Case-260909_inline.jpg.large_2x.jpg
- Licence: Apple Newsroom press image for editorial use; credit "Image: Apple" (cover credit = last caption line).
- Size 1306x1829. dl.py: ok, 0 faces, sha256 d7772a3fcc71cb6c. Local: _work/2026-12-22-hourly-1956/desks/idlytech/photos/Apple-iPhone-18-Pro-Clear-Case-260909_inline.jpg
- Framing: pipeline.framing ok, full-bleed 4:5, no enlargement (scale 0.83). Cover uses frame_clear/cover_source.png with focal [0.5, 0.3], zoom 1.0: cameras at y≈160-480, clear of the logo and above the headline block. Logo background luminance 178, the same as the 17 Dec and 20 Dec covers; the reviewer confirmed it is legible.
- Not a reused still: 17 Dec used Apple's iPhone 17 colour lineup.
- Tried and rejected: iOS 27 screen images (Siri Camera: logo on Dynamic Island, UI lettering behind the headline; Shortcuts, Messages, AirPods EQ: lettering or off-subject); iPhone 18 Pro hero and colour lineup, Siri onscreen-awareness (dl.py refused: faces); OS 27 device-family shots (devices sit mid-low, under the headline block).

## Tag
No tag. apple.com/in, apple.com/in/iphone, apple.com/newsroom and the iPhone 18 Pro newsroom page link no Instagram account (checked 22 Dec).

## Dropped (predicted ceilings from G1 review)
- #4481 OpenAI EIM1 agents' virtual "wedding"/"daughter" model: KILL. There is no actual-subject image (only a graphic or an office stand-in), no India stake, and weak keep. Ceiling about 9-10. The "wedding" flag is not gossip; it describes AI agents' behaviour.
- #4442 Google Connected Apps in AI Mode/Gemini India (8 apps): KILL. The image is likely a UI/logo graphic with lettering, the story restates Google's launch and reads close to product promotion, and the app list is not settled across sources. Ceiling about 11.
- Christmas "Tech Gifts by Budget" special: not stronger than this story at peak, and every price needs 2 same-day sources. Not built (tech still has 0 of 4).
- #4369 US chip export bills (no India stake), #4451 Meta Muse Network, #4449 LG-Google auto software, #4447 Samsung soundbars, #4434 Instinct/Amazon (US only): weaker, no India stake or narrow audience.
- Jio/Airtel tariff hike: analyst forecasts only, nothing announced. Lava Shark 3 / Vivo V80 FE launches: narrow buyers.
