# J.O.U Technologies International Ltd. — Website

A polished, fully responsive single-page marketing website for **J.O.U Technologies International Ltd.**, built with the supplied logo and a palette drawn from its navy, blue and green colors.

The site is static HTML, CSS and vanilla JavaScript — there is no build step, framework or package dependency. External resources are Google Fonts (Sora + Inter), with system font fallbacks, and the Form Submit service used to deliver contact-form enquiries.

## Preview locally

Serve the folder over HTTP (recommended, and required to test the contact form):

```powershell
# From the project folder, using any static server you have available
npx --yes serve .
```

Then visit the printed local URL. No installation or build is required.

You can open `index.html` directly to preview the design, but the contact form only sends when the site is served over `http://` or `https://` — FormSubmit rejects requests from pages opened as local HTML files.

## Live website (Surge)

The site is published permanently at:

**https://jou-technologies.surge.sh/**

It is a public static site — no login, no ngrok warning, valid HTTPS certificate. Hosting is on Surge's free plan under the `ochigbojohn10@gmail.com` Surge account.

To publish an update after editing the site files:

```powershell
# From the project folder
npx --yes surge . jou-technologies.surge.sh
```

The first publish from a new computer asks for the Surge account email and password. A copy of the account credentials is kept alongside the project folder at `C:\Users\HP\jtu-technologies-deploy-credentials.txt` — keep that file private. Surge stores the login token in `~/.netrc`. Deployment settings are in `.surgeignore` (keeps local-only folders such as `.ngrok/`, `.surge/` and `README.md` off the public site); `CNAME` records the live domain.

> **Account verification:** Surge emails a verification link after account creation. Open the email sent to `ochigbojohn10@gmail.com` and confirm the account to keep `jou-technologies.surge.sh` accessible.

The earlier ngrok share tunnel (`.ngrok/`) was only for previewing the local copy and is no longer needed for sharing the site.

## What's included

- **Sticky header** with scroll progress bar, active-section highlighting, logo, CTA and an accessible mobile drawer.
- **Hero** with a custom orbital globe illustration, animated network nodes, floating status cards and key proof points.
- **Stats strip** with count-up numbers (respects reduced-motion preferences).
- **Industry ticker** covering the sectors served.
- **Solutions bento grid** — six service cards (Cloud & Infrastructure is featured).
- **Why J.O.U** section with a global delivery panel and value propositions.
- **Our process** — four-step dark section with a call-to-action banner.
- **Client impact** case study with a hand-built analytics dashboard visual.
- **Client stories** — three testimonial cards.
- **FAQ accordion** with keyboard-accessible controls.
- **Contact section** with a validated enquiry form that sends submissions to `ochigbojohn10@gmail.com` through FormSubmit, with loading, error and success states plus a "Send another message" reset.
- **Footer** with logo, sitemap links, contact details and Privacy / Terms dialog.
- **Back-to-top** button, skip link, reduced-motion support and a focus-trapped mobile menu.

Clicking any solution card or footer solution link pre-selects that service in the contact form.

## Project structure

```
jtu-technologies/
├── index.html          # Page markup, inline SVG icon sprite, structured data
├── styles.css          # Design tokens, layout, components, responsive rules
├── script.js           # Navigation, reveals, counters, accordion, form, dialog
├── CNAME               # Surge production domain
├── .surgeignore        # Files kept off the public deployment
├── README.md
└── assets/
    ├── jou-logo.png        # Master transparent logo
    ├── jou-logo-web.png    # Optimised header/footer logo
    ├── og-image.jpg        # 1200 × 630 social sharing preview
    └── favicon.svg         # Globe/orbit favicon mark
```

## Customising

### Brand and content

- **Colours and fonts** live in the `:root` custom properties at the top of `styles.css`.
- **Copy, statistics, services, case study, testimonials and FAQs** are plain HTML in `index.html`.
- **Logo** references point to `assets/jou-logo-web.png`; replace that file to update the header and footer at once. `assets/jou-logo.png` is used for structured data and larger formats.
- **Social links** in the footer currently point to LinkedIn and X home pages — replace them with the company's real profiles.

### Contact form

The form is live and delivers enquiries to **`ochigbojohn10@gmail.com`** using [FormSubmit](https://formsubmit.co/):

- Client-side validation shows inline errors before anything is sent.
- Valid submissions are posted by `sendEnquiry()` in `script.js` to `https://formsubmit.co/ajax/ochigbojohn10@gmail.com`.
- Each email includes the client's name, email (set as Reply-To), company, phone, chosen service and message.
- A hidden honeypot field (`_honey`) helps reduce spam.
- If sending fails, the visitor sees an error with a direct `mailto:` fallback and can retry without losing their message.
- The form waits up to 120 seconds for FormSubmit before timing out; the service can occasionally take several seconds (or longer on slow connections) to respond.

**One-time activation:** FormSubmit requires the recipient to confirm the email address. An activation request was sent to `ochigbojohn10@gmail.com` — open that email and click the **Activate Form** link (check Spam/Promotions if it is not in the inbox). Alternatively, make one submission from the site once it is hosted over HTTP/HTTPS to trigger a fresh activation email. Enquiries are delivered automatically after activation.

FormSubmit has anti-spam limits, so if you expect high volumes or need file attachments, consider a dedicated form backend or CRM integration. The form's `action` attribute in `index.html` also points to FormSubmit as a no-JavaScript fallback.

If you change the receiving email, update it in **both** places: the `FORM_ENDPOINT` / `CONTACT_EMAIL` constants in `script.js` and the `action` plus contact links in `index.html` (and `README.md`).

### Legal dialog

Privacy notice and Terms of use text is stored in the `legalContent` object in `script.js`. The current wording is a reasonable starting template, not legal advice — have it reviewed before publishing.

## Business details

Updated with the details supplied by J.O.U Technologies International Ltd.:

| Field | Value |
| --- | --- |
| Email | `ochigbojohn10@gmail.com` |
| Phone | `+234 915 030 3642` (`+2349150303642`) |
| Address | No 15, Akanchawa Street, Igwuruta-Ali, Port Harcourt, Rivers State, Nigeria |

## Before sharing widely — please confirm

The remaining items below are placeholders or illustrative content. Replace them with verified details when available:

| Item | Current placeholder |
| --- | --- |
| Domain | Live on `https://jou-technologies.surge.sh/` (connect a custom domain later if wanted) |
| Social profiles | LinkedIn and X home pages |
| Experience | 12+ years, 250+ projects, 18+ countries, 99.98% uptime |
| Case study | 63% less downtime, 3.2× faster releases, 18 markets |
| Testimonials | Adaeze Okonkwo, Daniel Whitmore, Sofia Almeida (illustrative) |
| Legal pages | Privacy notice and Terms of use templates |

Also complete the one-time FormSubmit activation for `ochigbojohn10@gmail.com` so enquiries are delivered. If a custom domain is connected later, update the `og:image`, `og:url`, `twitter:image`, canonical link and JSON-LD `url` / `logo` values in `index.html`, then republish.

## Quality checks

Tested in headless Chrome at desktop (1440 × 900), laptop (1280 × 800), tablet (834 × 1112) and mobile (390 × 844) widths, both locally and on the published Surge URL:

- No horizontal overflow at mobile or desktop widths.
- No console errors.
- Automated axe-core scan reports **0 violations** at desktop and mobile widths.
- Mobile navigation, accordion, service pre-selection, form validation/success/reset and legal dialog verified through scripted browser interactions.
- Motion is disabled or reduced under `prefers-reduced-motion: reduce`.

## Browser support

Modern evergreen browsers (Chrome, Edge, Firefox, Safari). Uses `IntersectionObserver`, CSS custom properties, `grid-template-rows` animation and the native `<dialog>` element; graceful fallbacks are included for older dialog behaviour.

## Credits

Logo and brand supplied by J.O.U Technologies International Ltd. Typography by [Google Fonts](https://fonts.google.com/) (Sora, Inter).

