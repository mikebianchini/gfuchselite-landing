# gfuchselite-landing

Public site for www.gfuchselite.com (GitHub Pages, deploys from `main`, `CNAME` = www.gfuchselite.com). The coaching app is a separate repo (`mikebianchini/Gfuchselite`, app.gfuchselite.com).

- Right now `index.html` is a temporary "coming soon" page with an athlete sign-in (recap code -> https://recap.gfuchselite.com/<code>). The full landing page is saved on branch `full-landing-page`.
- Ship straight to `main`, then confirm the "pages build and deployment" run succeeded.

## Rules

- **No zoom when typing on mobile.** Every input, textarea and select must have a font size of 16px or more (iOS Safari zooms in on anything smaller). Keep the global rule in the `<style>` block. Don't disable pinch zoom to get this.
- Dark theme, volt accent `#D5FF5F`, Plus Jakarta Sans. Keep text easy to read over the background.
- Respect `prefers-reduced-motion` for any animation.
- Check phone layout first (402×874), then desktop (1366×900).
