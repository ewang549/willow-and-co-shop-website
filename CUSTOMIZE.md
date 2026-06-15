# Willow & Co. — Small Business Shop Template

A single, self-contained `willow-and-co.html` file. No build step, no dependencies — open it in any browser, or drag it onto Netlify, Cloudflare Pages, GitHub Pages, or any host.

## How to customize for a new shop

**You only edit ONE place.** Scroll to the bottom of the file and find:

```js
const SHOP = { ... }
```

Everything on the page — name, products, categories, hours, reviews, colors, photos — is generated from this one object. Change it, save, refresh.

### What to edit, in order

1. **Identity** — `name`, `tagline`, `eyebrow`, `copyright`.
2. **Colors** — the `colors` block recolors the *entire* site. The main ones to change are `primary`, `accent`, and `sage`.
3. **Photos** — the `images` block, plus the `img:` field on every product. Paste any URL, or **leave it as `""` to show a warm gradient block** (great before real photos arrive — it never looks broken).
4. **Announcement bar** — `announcement` (supports HTML like `<b>`).
5. **Content** — `trust`, `about`, `categories`, `seasonal`, `owner`, `reviews`, `community`, `loyalty`, `giftcard`, `faq`.
6. **Products** — three lists feed the page: `featured`, `bestSellers`, and `newArrivals`. They all use the same card, so add/remove items freely. Each takes `name`, `price`, `desc`, `img`, and `badges`. Badge options: `new`, `popular`, `handmade`, `local`, `limited`, `gift`.
7. **Categories** — the `categories` array. Each has an emoji `ic`, a `name`, and a `sub`.
8. **Hours** — set `closed: true` on a day to mark it closed; today's row auto-highlights.
9. **Contact** — `address`, `phone`, `email`, `parking`, `mapsLink` (powers the Directions button and the phone/email links).
10. **Socials** — the `socials` array; the label's first letter shows in the footer circle.

### Two things to wire up before a paying launch

- **The map** — the "Visit us" section has a styled placeholder. Replace the `<div class="map">…</div>` block with a Google Maps embed: Google Maps → *Share* → *Embed a map* → paste the `<iframe>`.
- **The forms** — the contact form, loyalty signup, and newsletter all show a success message on submit (working demos). To collect real submissions, point them at the shop's email or a free form service like Formspree. The handlers are clearly marked near the bottom of the script (`#contactForm`, `#loyaltyForm`, `#newsForm`).

### Already done for you
Mobile-first responsive layout, sticky mobile Visit/Shop bar, reusable product cards, scroll-in animations (respects reduced-motion), SEO metadata + Open Graph, LocalBusiness/Store structured data for Google, semantic HTML, keyboard-accessible buttons and labelled form fields, and a FAQ accordion.

> Selling tip: duplicate the file per client (`janes-flowers.html`), edit only the `SHOP` object, and you've got a finished, on-brand site in about 20 minutes. Putting the client's real name and a few real products in before you send the demo link closes far better than a generic version.
