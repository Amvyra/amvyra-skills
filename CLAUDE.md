# CLAUDE.md

Notes for Claude about this project. Read at the start of every session.

## This repo (amvyra-skills)
- This repo is the home for all the owner's Claude skills and plugins for the Amvyra store.
- New skills go in `plugins/`, as their own plugin or inside the matching plugin, and get listed in `.claude-plugin/marketplace.json`.
- Store theme files never go in this repo.

## About the business
- **Amvyra** sells heating pads for pets (dogs and cats).
- Key selling points: auto shut-off, 9 heat levels, free shipping, pet-safe gentle heat, soft easy-to-clean covers.
- Tagline used on the site: "Warmth for every paw".

## The real store (Shopify)
- The real store is **amvyra.com**, built on **Shopify** (Basic plan, prices in USD).
- This GitHub repo (amvyra-skills) is the home for the owner's Claude skills and plugins. It is not the real store.
- Status: launched and live (owner confirmed Dec 6, 2026). The old password-protected "Opening soon" page is no longer the state of the store.
- Live theme: "Amvyra redesign (Nov 22)" (published by the owner on Nov 22). Concept "Frost outside, ember inside": midnight/paper surfaces, logo red-to-orange gradient, Fraunces + Figtree, new sections `amv-hero`, `amv-split`, `amv-spotlight` (with crop-top setting), `amv-heat-dial` (with tip box), plus product-page tools `amv-fit` (size check, in/cm) and `amv-run-cost` (running cost, U.S./Europe), styles in `assets/amvyra-redesign.css`, rules in the theme's `DESIGN.md`. Created by Claude.
- Update (Nov 30): the live theme is now "Amvyra Main" (was "Amvyra round 4 preview"), white everywhere (`assets/amvyra-cleanup.css`, loaded last). The theme's `DESIGN.md` still describes the dark look. Brand facts for posts and pages are in `BRAND-KIT.md`.
- Unpublished, kept for rollback: "Amvyra main 2.0" (previous live) and "Amvyra main backup".
- Theme design polish lives in `assets/amvyra-polish.css` (loaded after `base.css` in `layout/theme.liquid`).
- Shipping: free on every order in the US ("Free shipping on every pad" across the site and the Shipping Policy page). Optional "Package protection" ($4.99) is offered at checkout on purpose; leave it.
- Delivery: 10 to 16 days from order (ships in 1–3 days), U.S. only. Email replies: within 24–48 hours. Main menu: Home page, Shop the tote (was Shop the pad until Dec 11), Contact, Track Your Order, FAQ. FAQ and Shipping Policy pages match this (updated Nov 22).
- Reviews: Judge.me. Offers/bundles: Pumper Bundles (colors set in the app; the redesign overrides the selected-offer outline and the review button in theme CSS).
- Shopify blocks deleting themes, and publishing themes Claude didn't create, through the connection; the owner does those in admin.
- Changes to the real store go through the Shopify connection, not this repo. Always ask before changing anything in the store.

### Products
- **Update (Dec 11, 2026): the store is tote-only.** The owner said "we are going in a different path now". The only active product is the Amvyra Foldable Keychain Tote Bag ($27.99, 6 colors, handle `amvyra-foldable-keychain-tote-bag-1`). The heating pad, both free gifts and all 3 drafts were archived (not deleted). The live theme is "Amvyra Reel Ready (Dec 11)" (tote-first, no pad anywhere; rules in its `DESIGN.md`), published by the owner. "Amvyra Main" (pad theme) is now unpublished. Main menu: Home page, Shop the tote, Contact, Track Your Order, FAQ. The notes below about the pad are history.
- Dec 12: added a slimmer header on scroll and a sticky add-to-cart bar that shows the picked color's photo. Edits to the live theme save as a version that only goes live after publishing, and publishing needs the owner's yes each time. Each tote color must stay linked to its own photo (variant image); deleting a linked photo blanks the color circles.
- Dec 12 (later): new home page published. The live theme is now "Amvyra Home B (Dec 12)" (a copy of Reel Ready). Home page, top to bottom: hero (unchanged), `amv-hello` ("Hi, we're Amvyra": a small family business, the owner and their dad), `amv-values` (What we stand for), `amv-feature` (main product card with color dots linking to each variant), `amv-life` (Life with Amvyra photo collage, the old "Where it goes" photos), `amv-promise` (shipping/help row). Styles at the end of `assets/amv-reel.css`. "Amvyra Reel Ready (Dec 11)" stays unpublished for rollback.
- **Main product:** Amvyra Auto Shut-Off Pet Heating Pad (Grey), **$64.99**. For cats and small dogs: 9 heat levels, timer that switches it off on its own, wipe-clean surface, chew-resistant cord.
- **Free gifts with purchase** (active, product type "Free Gift Items"):
  - Faux Fur Pad Cover (Grey or Brown), listed at $25.00. Zips onto the heating pad.
  - Pet Grooming and Massage Glove, listed at $12.99.
- Cat Nail Clipper ($12.99) was archived on Nov 30 (Black Friday is over). All Black Friday discounts and the FAQ's Black Friday section were deleted on Nov 30.
- Free gift rules confirmed by the owner (Nov 30): one fur cover free with every pad; the grooming glove is free with two or more pads. The Obstacle-Dodging Pet Ball was archived on Nov 30 and is in no offer. Pumper offer text (subtitles, % badges) lives in the Pumper app only; Shopify can't reach it, so the owner edits it there.
- **Drafts (not visible yet):** USB Heated Pet Bed ($69.99), Cat Teaser Wand, Paw & Nose Balm.
- **Archived:** older non-pet products from before the store focused on pets, and an older 3-setting heating pad. Ignore these unless asked.

### Collections and pages
- Collections in use: Home page, Winter Pet Essentials, Free Gifts.
- Published pages: Contact, FAQ, Shipping Policy, Your Privacy Choices.
- "cozyden" (probably an earlier store name) remains only in the archived Dog Chew Toy Carrot Rope's handle. The USB Heated Pet Bed's handle was changed to `amvyra-usb-heated-pet-bed`.

## Brand and tone
- Friendly, warm, cozy tone. Short, simple sentences.
- Colors (defined as CSS variables in `index.html`):
  - Background: `#fdf8f3` (warm cream)
  - Text: `#2b2420`, muted text: `#6b5f57`
  - Accent orange: `#e0703a` (hover: `#c65a27`)
- Fonts: **Fraunces** for headings and the logo, **Inter** for body text (Google Fonts).
- Rounded shapes: pill buttons, cards with rounded corners and a soft orange glow shadow.

## Old practice page
- `index.html` is an old practice page from learning GitHub. It is not part of the store.
- It is a single static page with all CSS inline in a `<style>` tag. No build step, no frameworks.
- Current sections, top to bottom: header (logo), hero with "Shop now" button, footer.
- A "3 reasons to choose Amvyra" cards section was tried and removed on purpose. Don't add it back unless asked.
- Known gap: the "Shop now" button links to `#shop`, but no element has that ID yet.

## Owner's dashboard (Nov 25)
- Private Claude dashboard: https://claude.ai/artifact/E2TwKqsVSfToGva1brDQeu ("Amvyra dashboard", Data type). Live from Shopify: password status, orders and sales, active products, discounts, theme. The Black Friday checklist and countdown were removed on Nov 30. Also recent Claude chats (Claude Code Remote connector), skills by plugin, and private notes.
- The owner asks Claude to change it any time: read the page file first, then edit through the artifact's data (ArtifactData), not this repo. Update the skills cards when plugins change.

## Skills organization (Nov 23)
- All skills live only in 5 plugins in `plugins/` (Website Design, Website Checks, Instagram, Marketing & Brand, Writing), listed in `.claude-plugin/marketplace.json`, with a map by section in `plugins/README.md`. The loose copies in `.claude/skills/` were removed on purpose.
- The owner installs them by uploading each plugin as a zip in the Claude app (Plugins → Add → Upload plugin). They show as `plugin:skill` (e.g. `instagram:ig-reel`) with a short, plain description, which the owner likes. Keep descriptions short: what it does + "Use when…".
- When the owner adds a skill: check it first, put it in the right plugin, update the map, bump the plugin version, validate (`claude plugin validate`), and send the new zip.

## How to work here
- The owner is learning, so explain changes in plain language and keep the code simple.
- Keep new sections consistent with the existing colors, fonts and card style.
- Make sure pages work on phone screens (no sideways scrolling).
- If a skill disagrees with the theme's `DESIGN.md`, `DESIGN.md` wins. Say what was overridden.
- Check before saying "done" on any design change, as its own step:
  1. Test first, fix nothing yet: desktop (1440px) and phone (390px) screenshots, every link, the phone menu, any forms, text contrast. On phones, measure that the page isn't wider than the screen; screenshots alone don't show sideways scrolling. List every problem.
  2. Fix 3 problems at a time, then test again. Stop when the list is empty or after 3 rounds, and report anything still broken.
- Commit and push finished changes to the working branch.
