# Tidepost Networks website

One page static site for Tidepost Networks, built to be hosted on GitHub Pages.

## Security design (by intent, not by patch)

- **Static only.** Plain HTML and CSS. No JavaScript at all, no database, no server code, no login, no forms, nothing stored. There is nothing for the December 2026 WordPress-style attacks to act on: no plugins, no dashboard, no database.
- **No external resources.** No CDNs, no web fonts, no analytics, no trackers, no third-party anything. The page loads only its own files, so there is no supply chain to poison.
- **Strict Content Security Policy** in the page head: default-src 'self', script-src 'none', form-action 'none'. Even if a file were altered, the page refuses to run scripts or submit forms.
- **No data collection.** Contact is an email link and outbound links to Contra, Gumroad, GitHub, LinkedIn, Facebook. The footer says so in plain words.
- **security.txt** published at /.well-known/security.txt with the business contact, the standard way for a security researcher to reach the owner.
- **Hosting posture.** GitHub Pages serves through GitHub's global CDN, so there is no server of ours for a DDoS to knock over; HTTPS is automatic.
- **Account posture (done Dec 20, 2026).** GitHub email privacy and push protection on; sign-in by SSH key and GitHub Mobile approval. Remaining step: add a passkey.
- **Repo rule.** This repo is public. Only files meant for the public go in it. No client data, no settings, no credentials, ever.

## Content rules carried from Tidepost standing policy

- No employer mention anywhere. Generic "technician" only.
- No security checkup offer until Joshua finishes school.
- Prices as published on Contra: systems $250 each, complete setup $950, care plan $149/mo, Bank File Fixer $49.
- Plain words: calls, jobs, estimates, reviews, invoices. No "AI-powered", no "platform", no "workflow" in customer-facing copy.

## Deploy (DONE Dec 20, 2026, at Joshua's approval)

Live at https://hunterj1125.github.io/tidepost-site/ from the public repo hunterj1125/tidepost-site, Pages serving branch main, root. Verified live over HTTPS after deploy: page, stylesheet, and proof images return 200, system names and availability line correct, no school or employer mention. The repo root carries an empty `.nojekyll` file; without it, GitHub's default build skips dot-folders and /.well-known/security.txt returns 404 (caught and fixed on deploy day).

Optional later: buy the domain and point it here, with Cloudflare's free tier in front.
