# PawGuard Shopify Store — Project Conventions

## Store facts
- Store: mwnyhj-kk.myshopify.com ("My Store"), owner login seoprotein@gmail.com
- Plan: Basic · Currency: USD (store default) · Timezone: EET · Business country: Bulgaria · Selling market: United States
- Target custom domain: paw-guard.com (registered at Namecheap)
- LIVE PRODUCT: "Parasite Cleanse Drops" gid://shopify/Product/10855491502408 (handle parasite-cleanse-drops-pawguard, created by owner 2026-11-21). The old one (10484819263816, handle parasite-cleanse-drops) is DRAFT; /products/parasite-cleanse-drops redirects to the new handle.
- Bundles (Cyber Week, 2026-12-02): 1 Bottle $49.99 (cmp $69.99) · "Buy 2, Get 1 FREE" = 3 bottles $98.99 (cmp $209.97) · "Buy 3, Get 2 FREE" = 5 bottles $148.99 (cmp $349.95). Subscription plans live in the Shopify Subscriptions app (not editable via our API); owner keeps them as is (1 bottle monthly, middle bundle every 2 months, largest every 3 months). Sale ends 2026-12-07T05:00:00Z; scheduled task trig_015azPQ8P75u6GcGwDaCYFhM restores pre-sale names/prices (2 Bottles $89.99/$139.98, 3 Bottles $119.99/$209.97).
- Live theme (owner published 2026-12-03): "PawGuard – working copy 13" (gid://shopify/OnlineStoreTheme/193568768328), role MAIN — Cyber Week bar, red offer box, new mobile menu live.
- Working copy for edits: "PawGuard – working copy 14" (gid://shopify/OnlineStoreTheme/193590952264) — adv-5 journal layout (pg-advertorial journal_layout: masthead "The PawGuard Journal", no sidebar/sticky/update banner, lead quote lifted from body .pgadv-lead). Mobile menu: snippets/pg-mobile-menu.liquid, see theme/notes/mobile-menu.md. Offer bar = sale TIME progress (start 2026-11-19T17:00Z). No fake "% claimed" (always in stock).
- "PawGuard – 2 bottles default" (192504430920): extra duplicate, not used (safe to delete if owner wants).
- Older backups: "PawGuard – working copy 9" (192705724744), "PawGuard – working copy 8" (192703430984), "Horizon" (192234422600).
- Gotcha: duplicated themes' JSON templates start with a /* */ comment -> strip it before jq (awk) or jq fails and you write an empty file.

## Always-do rules (updated 2026-11-13 by owner: "work on the live store from now on, don't ask for approval")
1. **No approval needed.** Make store changes directly and live (products ACTIVE + published, discounts active, pages published). Briefly say what you're doing as you go.
2. **Still confirm before anything that cannot be undone** (deleting products, files, themes, customers, orders) or that spends money.
3. **Live theme edits:** the Shopify tools refuse writes to the MAIN theme. So: duplicate the live theme (or reuse an unpublished working copy), edit + screenshot-check it, then publish it (if the tool refuses, ask the owner to click Publish in Online Store > Themes). Keep the previous theme as rollback.
4. **Log everything.** Every Shopify API mutation and every file change goes into PROGRESS.md (date, tool, operation, target ID, result), then commit + push to GitHub.
5. **No guessing IDs.** Look up IDs with a query first.
6. **No made-up content.** Never invent prices, reviews, testimonials, ratings, stats or endorsements. Customer photos and expert endorsements must be real.
7. **Beginner-friendly.** Explain in plain language and say where to click in Shopify admin to check the result.
8. **No secrets in files.** Never write API tokens or passwords into this repo.

## Workflow for each task
Do it live -> verify (query / screenshot) -> log in PROGRESS.md -> commit + push -> tell the owner what changed and where to see it.
