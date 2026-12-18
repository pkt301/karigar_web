# Karigar — Web

Marketing site, Privacy Policy, and Delete Account page for the **Karigar** Android app (`com.karigarpro.pro`) — on-demand home services that connect customers with nearby plumbers, electricians, carpenters, painters, and other karigars.

> **Tagline:** Har Kaam Ke Liye Sahi Karigar

## Files

| File                   | Purpose                                                                                  |
| ---------------------- | ---------------------------------------------------------------------------------------- |
| `index.html`           | Home / landing page with hero, features, "how it works", and download CTA.              |
| `privacy-policy.html`  | Hosted Privacy Policy (submit this URL to Google Play Console).                         |
| `delete-account.html`  | Account deletion instructions + email request page (required by Google Play).           |
| `PRIVACY_POLICY.md`    | Markdown copy of the Privacy Policy.                                                     |
| `assets/styles.css`    | Shared styling for nav, footer, buttons.                                                 |
| `assets/logo.png`      | App icon from Karigar (`assets/icon.png`) — nav, footer, hero, and social preview.      |
| `assets/favicon.png`   | Favicon copied from the app.                                                             |
| `assets/hero-bg.jpg`   | Worker photo used in the hero phone mockup.                                              |

## Contact email

All pages use **`pktiwari110487@gmail.com`** for support, deletion requests, and data inquiries.

## What to customize before publishing

- **Google Play URL** — update links if your package ID or store listing changes (`com.karigarpro.pro`).
- **Public site URL** — replace `https://karigarpro.example.com` in `sitemap.xml` once the site is hosted.
- **Effective date / Last updated** — currently `18 December 2026`.
- **Third-party services table** (Privacy Policy) — add or remove rows to match SDKs you actually use (MSG91 / Twilio SMS, DeepSeek assistant).

## Hosting

Deploy this folder to any static host (GitHub Pages, Netlify, Cloudflare Workers, Firebase Hosting).

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Submit to Google Play Console

1. **Privacy policy:** Play Console → App → **Policy → App content → Privacy policy** → paste the URL of `privacy-policy.html`.
2. **Account deletion:** Play Console → App → **Policy → App content → Data deletion** → paste the URL of `delete-account.html`.

## License

The Privacy Policy text is a starting template for the Karigar app and should be reviewed by a qualified professional if you have legal concerns specific to your jurisdiction.
