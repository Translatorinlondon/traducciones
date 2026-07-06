# Translator in London — Language Gateway

Landing page for **www.translatorinlondon.com** that routes visitors to:

- **English:** https://spanishtranslatorlondon.com
- **Español:** https://www.traductorenlondres.com

Single self-contained `index.html` (no build step, no dependencies). Brand colours: deep red `#971414` / `#bf0000`, charcoal `#3c3c3c`, white.

## Host on GitHub Pages

1. Create a new repository on github.com (e.g. `translatorinlondon`), public.
2. Upload `index.html` and `CNAME` to the repository root (Add file → Upload files).
3. Go to **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
4. In your domain registrar's DNS for `translatorinlondon.com`, add:
   - `CNAME` record: `www` → `<your-github-username>.github.io`
   - Four `A` records for the apex domain (`translatorinlondon.com`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
5. Back in **Settings → Pages**, confirm the custom domain shows `www.translatorinlondon.com` and tick **Enforce HTTPS** (available once DNS propagates, up to 24h).

## Quote form — one-time activation required

The "Get a quote" form (with document upload) delivers submissions by email via [FormSubmit.co](https://formsubmit.co) — free, no account needed.

**Before it works, activate it once:**

1. After the site is live, open the page and submit a test quote request yourself.
2. FormSubmit will send a confirmation email to **contact@spanishtranslatorlondon.com** — click **Activate** in that email.
3. From then on, every submission (including attached documents, up to 5 MB) arrives in your inbox.

Optional hardening: after activation, FormSubmit's welcome email gives you a random alias (e.g. `formsubmit.co/abc123...`). Replace the email address in the form's `action` attribute in `index.html` with that alias so your address isn't visible in the page source.

## SEO / AEO features included

- Title, meta description, canonical URL, robots
- `hreflang` alternates (en / es / x-default)
- Open Graph + Twitter Card tags
- JSON-LD structured data: `ProfessionalService` (contact, founder, credentials, services) and `FAQPage` — readable by Google and AI answer engines
- Semantic HTML, mobile-responsive, no external resources (fast load)
- Browser-language detection highlights the visitor's likely language choice
