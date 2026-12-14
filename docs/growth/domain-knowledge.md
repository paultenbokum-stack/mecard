# Smart business card industry: running domain knowledge

The weekly growth routine adds to this file. Newest entries go at the top of each section. Treat vendor blogs as directional only.

## Market
- Size estimates conflict heavily: about USD 214m (2025) → 528m (2035) at 9.5% CAGR (MRFR), and about USD 239m in 2026 at 12.2% (RepCard). One MRFR page says "USD 181bn", which is clearly an error. Do not quote a single figure. (Added 2026-11-30)
- Hardware is moving beyond cards to NFC stands, pens, badges and smart rings. Vendors pitch them as corporate gifts. (2026-11-30)

## Competitor pricing (team tiers, USD)
- Team tiers are sold per seat and upgraded from one admin console: Wave Teams (3-seat minimum, bulk profile editing, locked fields), V1CE Teams (upgrades apply immediately), Kado (free individual cards first, then upgrade to Business for admin and CRM sync). Blinq and Wave sell 100–500+ seat enterprise deals through sales. MeCard sells Pro one profile at a time. (2026-12-14)
- Blinq: $4.99/user/mo annually ($6.99 monthly), 5-seat minimum.
- HiHello: $5/user/mo annually ($6 monthly), teams of 5–100.
- Popl: no public pricing, quotes after a demo. Criticised for event focus, paywalled analytics and recipient spam.
- RepCard: from $12/user/mo, CRM-style.
- Implication for MeCard: public per-person team pricing in ZAR (shipped 10 Nov) is a real differentiator against Popl-style "book a demo". Competitors charge per seat per month, whereas MeCard sells a card plus profile. Lead with total cost over 12 months. (2026-11-30)

## Buyer behaviour and seasonality
- 2026 pre-shutdown week (7–12 Dec): no spike in team orders. One R716 bundle, plus an R9,080 EFT paid for an order placed on 24 Nov. For-teams sessions rose from 6 to 11, and 2 dormant team accounts were browsing prices. Interest arrives before the shutdown, but orders probably come in January. Verify in Jan 2027. (2026-12-14)
- Email-signature links are a standard channel in the category. Vendor surveys (not independent) say about 42–48% of marketers use signatures to drive traffic. MeCard's first signature-link and watermark views appeared in Dec 2026. (2026-12-14)
- Corporate buyers expect delivery 3–7 business days after artwork approval (TAPiTAG). MeCard's 2–3 working-day rush beats this. Use it in December messaging. (2026-11-30)
- In South Africa most businesses close from mid-December to early January. Expect team orders for new-year staff just before the shutdown, then a lull. (Hypothesis, to verify against 2026 data in January.)
- Last full trading week before the South African shutdown is about 7–12 Dec. Team demand in 2026 had already faded by late November (For-teams sessions 26 → 5–6 a week). Watch whether a pre-shutdown spike appears. (2026-12-07)
- AI-assistant referrals are emerging: first chatgpt.com signup on 23 Nov 2026. Keep /free/ and /for-teams/ easy for LLMs to cite (clear pricing, FAQs). (2026-11-30)

## MeCard-specific patterns (from insights data)
- Team admins with many Standard profiles click the Pro upsell but do not buy, because Pro is sold per profile (#3812: 33 profiles, 3 Pro clicks, checkout started, no purchase, 8 Dec). A bulk team upgrade is a missing product. (2026-12-14)
- Buyers visit /contact-us/ before paying. Both buyers in the week of 7 Dec did, including one who came back 4 hours later to buy. Reassurance (WhatsApp/phone) near checkout is likely to help. (2026-12-14)
- EFT conversions lead cash by about 2 weeks (the #856 order was placed 24 Nov and paid 7 Dec). Read Ads ROAS with that lag in mind. (2026-12-14)
- The `upsell_viewed` event fires per profile row per render on Manage. A 33-profile account produced 656 events in one morning, so upsell-view counts are inflated. Use distinct users per placement until it is deduplicated. (2026-12-14)
- Publish rate since 26 Oct: desktop 33% (5/15), phone 21% (4/19). (2026-12-14)
- Onboarding completion since 26 Oct: desktop 63% (5 of 8), phone 33% (4 of 12). Most new signups use Google sign-in on a phone, and the drop-off is at the first "basics" step. (2026-12-07)
- First complete viral-loop conversion on 2 Dec 2026: an NFC tap, then a vCard save, then the post-save CTA, then sign-up. The CTA has had 1 click in about 280 views over 4 weeks, but that click converted. (2026-12-07)
- A Pro upsell on locked onboarding steps can pull new users into checkout before they have a live profile. #9892 abandoned checkout and was left with an unfinished profile. Monetise after the first moment of value. (2026-12-07)
- EFT team orders can sit on hold for 2+ weeks, and they are already counted as conversions in GA4 and Ads (since 15 Nov). Payment chasing has a direct effect on revenue. (2026-12-07)
- NFC taps bring about 85–90% of public profile views. Cards that are physically linked to a profile are the engagement engine. (2026-11-30)
- Revenue is lumpy and depends heavily on a few agency/reseller accounts (#856: 599 profiles, R652k lifetime). Keep those accounts happy and offer them reseller tooling. (2026-11-30)
- The viral "get your own" CTA gets about 25–80 views a week with roughly zero clicks since mid-November. It is not working yet. (2026-11-30)
- Releases lift conversion for about one week, then traffic falls back to baseline. Traffic acquisition is the constraint, not the funnel. (2026-11-30)

## Industry practice
- Wallet-pass vendors treat the pass as part of onboarding ("add to Wallet" as the first moment of value), not a step after signup. No published completion-rate benchmarks exist for card apps. The evidence is vendor guidance only. (2026-12-07)

## Sources
- https://wavecnct.com/pricing
- https://intercom.help/v1ce/en/articles/13893647-what-is-the-difference-between-plus-and-teams
- https://kadonetworks.com/ln/digital-business-cards/for-teams-enterprise
- https://support.blinq.me/en/articles/76752-blinq-plans-overview-free-premium-business-enterprise
- https://wavecnct.com/blog/email-signature-statistics (vendor-authored)
- https://www.uniqode.com/blog/?p=21871 (vendor-authored)
- https://passkit.com/blog/best-practices-for-customer-onboarding-mobile-wallet-passes/
- https://www.pushwoosh.com/blog/digital-business-card-apple-wallet/
- https://blinq.me/blog/comparing-costs-of-digital-business-card-platforms-in-2025-blinq
- https://blinq.me/blog/best-digital-business-card-solutions-for-teams
- https://repcard.com/blog/best-digital-business-card-platforms
- https://www.marketresearchfuture.com/reports/digital-business-card-market-growth-10696
- https://tapitag.co/pages/corporate-gifting
- https://wavecnct.com/ar/blogs/best-popl-alternative (competitor-authored)
