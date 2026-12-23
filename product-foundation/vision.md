**Revision:** 9

# Product Vision: Local Deal Discovery

## 1. Product Vision

**Every shopper in India's tier 2/3/4 towns, and the villages around them, checks what nearby shops offer before buying online.**

Shoppers discover products through short videos, then buy from Amazon or Flipkart because local shops are missing from that moment, even when a shop nearby has the item today at the same or a lower price. We believe putting local shops into short video will win back some of those purchases. This is unproven.

**We are winning when** shoppers check it before each market visit or big purchase, shops keep posting, and redeemed coupons grow town by town.

**Market:** local retail shops selling goods. Restaurants and services come later.

## 2. Competitive Landscape & USP

| Alternative | The gap we see |
|---|---|
| Shoplook | Local shop videos, but no coupon or proof of visit described |
| MyLocalGo | Video deals and redemption already; no video-level result for shops described |
| DealChowk | Counter verification and deal ads; no video-level result described |
| Instagram, YouTube | Huge audience, not organised around nearby offers today |
| Amazon, Flipkart, quick commerce | Cannot show what a known local shop has now |

Local deal videos are not new. **Our wedge: a shop sees which video brought a redeemed coupon to its counter.**

Two things make it work:
- **Effortless supply:** a shop sends a 10–15 second video of its products by message; we review, tag and publish it.
- **Density before spread:** open a town only when enough shops are active.

## 3. Target User Personas (Hypothesis)

| Persona | Job to be done |
|---|---|
| Price-checking buyer | "Before I order this phone accessory or appliance, is it cheaper and available nearby?" |
| Family shopper | "Before we go to the market, what is worth seeing?" |
| **Village shopper** (primary shopper) | "Is it worth the trip to town?" |
| New shop owner | "Let people nearby know I exist." |
| **Established shop owner** (primary shop) | "Show me what my promotion brings back." |
| Local operator (our side) | "Keep shops posting and the feed fresh." |
| Platform admin (our side) | "Keep harmful content out and answer for it." |

## 4. Platform & Surface Strategy

Assumes shoppers use Android phones and shop owners already use WhatsApp.

* **Launch, in order:** (1) WhatsApp for shops, so supply exists first; (2) an internal web console for our local operator and platform admin; (3) a mobile shopper experience on Android, where a shared deal link opens without installing anything. Native app or installable website is still open.
* **Later:** iOS for shoppers; a self-serve shop app.
* **Excluded:** desktop, TV and wearables for shoppers, since none fits a quick video followed by a shop visit.

## 5. Master Feature List (MVP vs Future Scope)

**MVP: prove that a video can bring a buyer to a counter**
1. Nearby short-video deal feed, in the shopper's language
2. One-time coupon, saved for the next visit and redeemed at the shop
3. Call, message or get directions to the shop, and share a deal as a link
4. Video submission by message from registered shops only, reviewed before publishing
5. Shop results per video
6. Reporting, takedown, warning and removal of shops that break content rules, and protection against fake views and coupon misuse

**Future:** category expansion, restaurants and services, deal alerts, self-serve publishing, featured and brand-funded promotion, demand insights.

**Not planned:** sending the video file itself, delivery, in-app payment, platform-funded discounts, rewards games.

## 6. Non-Functional Requirements (NFRs)

Targets are interim assumptions until the metrics plan sets them.

* **Scalability:** a new town needs no product rebuild. Interim: 100 town clusters.
* **Performance:** usable on low-cost phones, weak networks and small data packs. Interim: 95% of videos start within 2 seconds on 4G and 4 seconds on slower networks.
* **Availability:** coupon redemption is the most critical journey. Interim: 99.5% uptime, confirmation within 10 seconds.
* **Trust & Safety:**
  - No video shows a real person: no faces, bodies or hands, including reflections. One that does is not published. Mannequins, pictures printed on packaging and voice-over are allowed.
  - The operator visits and verifies a shop before its first video goes live.
  - Nothing from a shop (video, name or offer text) is published without review. Obscene, unlawful, misleading or off-topic content is rejected.
  - A reported video is hidden automatically until it is checked, at any hour, with protection against false reports. Repeat offenders are removed, with a way to appeal.
* **Security:** accounts and personal data are protected against unauthorised access; our staff see only what their role needs, and their actions are traceable.
* **Privacy & Compliance:**
  - DPDP Act 2023 and Rules 2025, designed in from the start: clear consent in the shopper's language, minimum data, easy deletion, breach notification. Core duties are reported to apply from May 2027.
  - Adults only (18+) at launch. Location only with consent, never tracked continuously. No sale of personal data; shops get only what a redemption needs.
  - IT Intermediary Rules, as amended in 2026: grievance officer and fast takedown of published videos.
  - Offers must be truthful, with conditions visible. Personal data is stored in India.
  - Shoppers are told before a call or message reveals their number to a shop.
  - Data and removed videos are kept only as long as needed or as law requires; periods are set before launch.

## 7. Research & References

Internal: `idea_brief.md`, `competitive-analysis.md` (rev 2). Legal points rest on commentary and need legal confirmation.

- [Shoplook](https://shoplook.in/) · [MyLocalGo](https://play.google.com/store/apps/details?id=in.mylocalgo.twa) · [DealChowk](https://dealchowk.in/)
- [Short-video discovery in smaller cities](https://www.medianews4u.com/55-8-of-bharat-z-discover-brands-on-instagram-73-1-rely-on-personal-recommendations-report/)
- [DPDP Act and Rules enforcement](https://www.amsshardul.com/insight/enforcement-of-the-dpdp-act-and-notification-of-the-dpdp-rules/)
- [IT Rules amendment 2026](https://www.legal500.com/intelligence/india/media-telecoms-it-entertainment/update-overview-of-the-it-intermediary-amendment-rules-2026)

## Revision Log

- rev 3 — Tightened to vision level; PRD-level rules removed. See product-foundation/critique/vision-critique.md
- rev 4 — Added villages around the towns and the village shopper.
- rev 5 — Deals are shared by link only, not as video files.
- rev 6 — Aligned with personas: primary users, operator, saved coupons, success measure.
- rev 7 — Removed material deferred to go-to-market.
- rev 8 — Added trust and safety, security, retention, the platform admin and the no-humans rule.
- rev 9 — Closed review gaps: shop verification, auto-hide, content scope, phone numbers.
