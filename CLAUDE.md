# gfuchselite-landing

Public site for www.gfuchselite.com (GitHub Pages, deploys from `main`, `CNAME` = www.gfuchselite.com). The coaching app is a separate repo (`mikebianchini/Gfuchselite`, app.gfuchselite.com).

- `index.html` is the full landing page (Dec 5 2026, for Twilio A2P carrier review): what Gina offers, who it's for, Pittsburgh area, an email link (gina@gfuchselite.com). **Don't list Gina's phone number** (Mike, Dec 2026). Dec 29 2026 (Mike): no text message info on the home page (SMS note and footer link removed); `sms.html`, `privacy.html` and `terms.html` keep it. No booking form. Dec 29 2026 (Mike): the "Inquire about training" buttons open the request form at https://data.gfuchselite.com/join (served by the app repo's state worker). Dec 29 2026 (Gina's copy): the page no longer says she is not accepting athletes; it has "Inquire about training" buttons and a "Request recruiting info" email button. Keep the privacy and terms links. "Athlete sign in" links to https://app.gfuchselite.com/?athlete=1. The old "coming soon" page is in git history (commit 2873f89).
- Keep the site public, with no login wall, and keep the business name, use case and the `sms.html` page consistent with the Twilio brand/campaign registration (legal name GINA FUCHS ELITE FASTPITCH).
- Ship straight to `main`, then confirm the "Deploy site (Pages)" run succeeded (docs-only commits skip it).

## Rules

- **No zoom when typing on mobile.** Every input, textarea and select must have a font size of 16px or more (iOS Safari zooms in on anything smaller). Keep the global rule in the `<style>` block. Don't disable pinch zoom to get this.
- Dark theme, volt accent `#D5FF5F`, Plus Jakarta Sans. Keep text easy to read over the background.
- Respect `prefers-reduced-motion` for any animation.
- Check phone layout first (402×874), then desktop (1366×900).
