# Carter Mullins Band Website — WordPress Portfolio Case Study

> A portfolio case study documenting responsive web design, layout improvements and custom CSS work carried out on the **Carter Mullins** band website, built on WordPress with the Elementor page builder and the Astra theme.

**Live website:** https://cartermullins.com

---

## Table of contents

1. Project overview
2. Project objective
3. My role
4. Technologies used
5. Main features
6. Development process
7. Responsive design
8. Problems and solutions
9. Screenshots
10. Custom CSS examples
11. Testing performed
12. Challenges
13. Lessons learned
14. Future improvements
15. Project status
16. Credits
17. Ownership and privacy notice
18. Contact

---

## 1. Project overview

Carter Mullins is an Australian outlaw-country / cowpunk act. The website presents the artist's brand, latest release and upcoming shows, and gives fans clear paths to streaming platforms and social channels.

The site is a compact, image-led WordPress build. It is structured around a strong homepage hero, a "Latest Release" section with streaming links, a Tour page with event posters, and a simple contact form. This repository is a **case study** of the front-end and website-administration work I contributed — it does **not** contain the production WordPress files.

## 2. Project objective

Present the artist professionally on a fast, mobile-friendly website that:

- Leads with a bold, full-bleed hero and clear brand identity.
- Makes it easy to listen (Spotify, YouTube, Apple Music).
- Shows upcoming shows with readable event posters.
- Works cleanly across desktop, tablet and mobile.
- Keeps navigation and calls-to-action simple and consistent.

## 3. My role

I contributed to the front-end presentation, responsive behaviour and ongoing website administration of the site. My work included:

- Page layout improvements and visual design refinements in Elementor.
- Astra theme configuration and custom CSS for spacing, alignment and containment.
- Responsive tuning for desktop, tablet and mobile breakpoints.
- Organising content and improving the navigation and calls-to-action.
- Integrating social media links (Facebook, Instagram, TikTok) and music streaming buttons (Spotify, YouTube, Apple Music).
- Tour page improvements, including event poster presentation.
- Custom CSS troubleshooting and cross-device testing.
- General optimisation and website maintenance.

> This is described as a **website improvement, customisation and administration** project. I did not create the artist's brand, photography, music or event artwork — see the ownership notice below.

## 4. Technologies used

| Area | Tools / tech |
|------|--------------|
| CMS | WordPress |
| Page builder | Elementor |
| Theme | Astra |
| Styling | CSS, custom CSS |
| Markup | HTML (via WordPress/Elementor output) |
| Design targets | Responsive (desktop / tablet / mobile) |
| Integrations | Spotify, YouTube, Apple Music, Facebook, Instagram, TikTok |

## 5. Main features

- **Hero section** — full-bleed image with the artist name, tagline and two primary CTAs ("Listen Now", "See the Shows").
- **Latest Release section** — short copy plus streaming buttons and a "Now Playing" card.
- **Tour page** — "Upcoming Shows" heading with an event poster and show details.
- **Contact page** — simple Name / Email / Message form.
- **Consistent navigation** — Home, Contact, Merch, Tour, with social icons in the header and footer.
- **Responsive layout** — adapts from wide desktop down to mobile.

## 6. Development process

1. Reviewed the existing pages and identified layout, spacing and responsiveness issues.
2. Adjusted Elementor sections and Astra settings for a cleaner visual hierarchy.
3. Added targeted custom CSS to fix alignment, spacing and image containment.
4. Tuned breakpoints so the hero, buttons and posters behaved on smaller screens.
5. Verified streaming and social links and tidied the calls-to-action.
6. Tested across desktop, tablet and mobile and refined based on findings.

## 7. Responsive design

The site uses a standard responsive viewport and is tuned at three levels:

- **Desktop** — full-width hero, two-column "Latest Release" layout.
- **Tablet** — reflowed spacing and adjusted button widths.
- **Mobile** — stacked content, condensed navigation, posters constrained so they never overflow their container.

Representative, sanitised CSS used for these adjustments is in [\`/css-examples\`](./css-examples).

## 8. Problems and solutions

**Problem 1 — Event posters overflowed on mobile.**
Tall event poster images pushed past their container on small screens, causing horizontal scroll.
**Solution:** constrained images to \`max-width: 100%\`, set \`height: auto\` and centred them within a max-width wrapper. See [\`css-examples/responsive-poster.css\`](./css-examples/responsive-poster.css).

**Problem 2 — Hero spacing and CTA alignment differed between desktop and mobile.**
The hero text and buttons needed different spacing rules per breakpoint to stay readable.
**Solution:** breakpoint-specific padding and stacked buttons on mobile. See [\`css-examples/mobile-responsive-rules.css\`](./css-examples/mobile-responsive-rules.css) and [\`css-examples/desktop-layout-fix.css\`](./css-examples/desktop-layout-fix.css).

## 9. Screenshots

Screenshots of the public website are stored in [`/screenshots`](./screenshots). All captures are of publicly accessible pages only — no WordPress admin, usernames, analytics, licences or backend settings are shown.

### Homepage — hero (desktop)

![Carter Mullins homepage hero on desktop](./screenshots/homepage-desktop.png)

*Full-bleed hero image, brand wordmark, tagline and primary call-to-action buttons, with the main navigation and social icons.*

### Latest Release (desktop)

![Latest Release section on desktop](./screenshots/latest-release-desktop.png)

*Two-column release section with streaming links (Spotify, YouTube, Apple Music) and a "Now Playing" card.*

### Tour (desktop)

![Tour page on desktop](./screenshots/tour-desktop.png)

*Upcoming shows layout with the event poster and heading.*

### Contact (desktop)

![Contact page on desktop](./screenshots/contact-desktop.png)

*Simple, accessible contact form (name, email, message). No submitted data or private information is shown.*

> **Mobile captures:** Mobile/responsive screenshots are planned (homepage mobile, mobile navigation and a desktop-vs-mobile comparison). They will be added once captured on a mobile device or emulator. The responsive behaviour itself is documented in section 7 and demonstrated by the CSS in [`/css-examples`](./css-examples).

## 10. Custom CSS examples

The [\`/css-examples\`](./css-examples) folder contains **sanitised, reconstructed** examples that represent the type of adjustments made. Elementor-specific IDs and any private identifiers have been removed and replaced with generic, readable class names.

- \`responsive-poster.css\` — keep tall posters inside their container.
- \`desktop-layout-fix.css\` — desktop-only hero/section spacing.
- \`mobile-responsive-rules.css\` — mobile stacking and spacing.
- \`image-containment.css\` — safe, responsive image containment.
- \`elementor-customisation-notes.md\` — notes on the Elementor approach.

## 11. Testing performed

- Manual cross-device checks (desktop, tablet, mobile widths).
- Verified all navigation, social and streaming links resolve.
- Checked the contact form fields render and are usable.
- Confirmed images scale and stay contained across breakpoints.

## 12. Challenges

- Balancing a bold, image-heavy design with clean mobile behaviour.
- Overriding page-builder defaults with maintainable custom CSS.
- Keeping visual consistency across pages built with different sections.

## 13. Lessons learned

- Small, well-targeted CSS rules solve most page-builder layout issues.
- Testing early at mobile widths prevents overflow and spacing surprises.
- Clear naming and comments make custom CSS easier to maintain and hand over.

## 14. Future improvements

- Add live streaming embeds when release links are finalised.
- Expand the tour list into a repeatable, structured events layout.
- Add basic performance passes (image sizing, lazy loading review).

## 15. Project status

**Live and maintained.** This repository is a documentation-only case study and is updated as the presentation evolves.

## 16. Credits

- **Artist / brand / content / imagery / music:** Carter Mullins (© their respective owner).
- **Front-end improvements, responsive design, custom CSS & website administration:** Fabricio Marques Franca.

## 17. Ownership and privacy notice

This repository is a **portfolio case study**. It is **not** the source code of the production website.

- All website content, branding, band name, logos, photography, event artwork and music belong to **Carter Mullins** (their respective owner). Nothing here implies ownership of that intellectual property.
- No WordPress core, theme or plugin source files are included.
- No passwords, usernames, database details, licence keys, API keys, backups, analytics or any confidential backend data are included.
- CSS examples are **sanitised / reconstructed** representations for demonstration only.

If the website owner requests it, this repository will be amended or removed.

## 18. Contact

- **LinkedIn:** https://www.linkedin.com/in/fabricio-marques-franca/
- **GitHub:** https://github.com/fabriciofranca
- **Live project:** https://cartermullins.com
