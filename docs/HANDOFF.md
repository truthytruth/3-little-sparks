# Handoff: where things stand

Read this first in a new session (after `CLAUDE.md`).

## Current state (2026-11-02)
- Live at https://3littlesparks.com (GitHub Pages). Links: Whatnot and Vinted. The Mercari shop
  was removed on 2026-10-15.
- 2026-12-17 (owner's request): the Vinted link was removed (button, Google structured data and
  page descriptions). Whatnot is now the only shop link. Older notes below that mention Vinted are history.

## Planned: the site becomes a shop (2026-11-24)
- Owner's decisions: a full shop (galleries, product pages, cart, Stripe checkout) fed from Spark Stock,
  built there as the Pro "Website shop" feature; this site is the first shop. Whatnot and Vinted stay;
  sales on any side keep the others in step. Own Stripe account for 3 Little Sparks, live postage
  (labels in Pirate Ship), Michigan 6% tax on items for Michigan orders only, shipping not taxed.
- Plan: `docs/plans/WEBSITE_SHOP_PLAN.md` in `truthytruth/Spark-Stock`. Wording, look and policies on this
  site are approved by the shop owner before any change here.

## Shop on the page (live 2026-11-25, owner's yes; the shop is still closed, so the public sees the page as before)
- The page loads Spark Stock's shop script (`https://sparkstock.app/shop/embed.js`) into `#shop`.
  While the shop is closed the page looks exactly as before (big Whatnot/Vinted buttons, "coming
  soon"). Once it's open, or with `?preview=<key>` (the key is in Spark Stock › Settings › Website
  shop), the logo shrinks, Whatnot and Vinted become a compact row up top, and the shop shows under
  "Shop our pieces". The `body:has(#shop[data-spark-shop-state="ready"])` rules do the switch.
- Shop colors and fonts come from the page's `--spark-shop-*` variables (plum buttons, Nunito and
  Cormorant Garamond). Plan: `docs/plans/WEBSITE_SHOP_PLAN.md` in `truthytruth/Spark-Stock`.

## Email on the domain (live 2026-11-26)
- Real inboxes via **iCloud+ Custom Email Domain** (free with the family iCloud plan), not forwarding.
  The domain is on the owner's Apple account, shared with family: `support@3littlesparks.com` is the
  owner's; the shop owner has her own address on it in her own iCloud Mail. Both tested (receive).
  `sparkstock.app` is set up the same way (owner only, `support@`), receive and reply tested.
- DNS (Cloudflare): Apple's Cloudflare auto-setup replaced Email Routing's MX with iCloud's, merged
  the root SPF (`include:_spf.mx.cloudflare.net include:icloud.com`), added `apple-domain=` TXT and
  the `sig1._domainkey` CNAME. Website, Google verification, and Spark Stock's `cf-bounce` sending
  records were left alone.
- Setup tips: manual setup isn't offered for Cloudflare domains, so use Apple's Cloudflare route
  ("Unlock Email Routing records", then authorize). Add addresses as **new**, not "existing", unless
  they already receive mail, or Apple's check email goes nowhere.
- Cloudflare forwarding: the `support@sparkstock.app` rule was switched off (not deleted) on
  2026-11-26, owner's yes; 3littlesparks.com had no active rules. Email Routing itself was left on on
  purpose: disabling it can remove the DNS records it manages (the merged SPF) and Spark Stock's
  sending shares that Cloudflare email setup.

## 2026-12-04: shop preview for the owner's wife
- **https://preview.3littlesparks.com** (owner's yes): a look-only preview of the planned site (shop with
  sections, item page with photo gallery, cart, checkout in her colors, shipping & policies draft) using 19
  of her real items and photos from Spark Stock; 3D prints and Accessories are samples. Nothing can be
  bought (Pay buttons only show "Preview only"); `noindex` everywhere.
- Hosted as the Cloudflare **Worker `3ls-preview`** (pages and photos inside the script) with a Workers
  custom domain; not in this repo. Built from the design mock-up (claude.ai artifact). An empty Pages
  project `3ls-preview` is left from a first attempt (this environment can't upload to Pages directly).
- To take it down: delete the Worker's custom domain and the Worker in Cloudflare (Workers & Pages).
- Open: her answers on the mock-up (look, sections, About box, policy wording and [bracketed] details,
  social links), then the real site change here on a branch.
