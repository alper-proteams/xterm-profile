# Personal Portfolio Site

Minimal personal portfolio for **Alper Semerci**.

## Overview

This project is a static HTML/CSS/JS portfolio focused on a clean editorial layout inspired by both light and dark minimal design directions.

## Features

- Single-page portfolio with links to articles and case studies
- Light and dark theme support
  - Toggle button in the top bar
  - Theme preference saved in `localStorage`
  - Uses system theme as fallback
- Click-to-toggle profile photo reveal
  - Starts with `2F1B37AD4236.PNG`
  - Toggles to `1689332889717.jpg` when clicked
- Three indexable case studies with shared responsive styling
  - Reliable enterprise AI search for regulated knowledge
  - AI-powered media discovery for Lifebox
  - An AI agent delivery team, illustrated with dashboard captures
- Responsive design for desktop and mobile
- Privacy-first analytics consent
  - Google Analytics loads only after explicit opt-in
  - Consent choice is stored locally and can be changed from every page
  - Portfolio-specific contact, case-study, and print events
- A `noindex` privacy and analytics notice
- DevTools easter egg
  - Prints colorful console messages when DevTools is detected open

## Project Structure

- `index.html`: Portfolio homepage and article list (`#articles`)
- `articles/<slug>/index.html`: Individual articles, using the shared case study styles and theme script
- `articles/article.css`: Responsive article layout
- `case-studies/reliable-enterprise-ai-search/index.html`: Enterprise AI search case study
- `case-studies/ai-media-discovery/index.html`: Lifebox media discovery case study
- `case-studies/ai-agent-delivery-team/index.html`: AI agent delivery team case study, with its images and share image (`og.jpg`) in the same folder
- `case-studies/case-study.css`: Shared case-study layout and responsive styles
- `case-studies/case-study.js`: Shared case-study theme behavior
- `analytics.js`: Shared consent, Google tag loading, and analytics events
- `analytics.css`: Shared consent and analytics-settings presentation
- `privacy/index.html`: Privacy and analytics choices
- `2F1B37AD4236.PNG`: Primary profile image
- `1689332889717.jpg`: Alternate/reveal profile image

## Run Locally

No build step is required.

Run `python3 -m http.server 8000` from the repository root and visit `http://localhost:8000/`.

## Customize

Common edits in `index.html`:

- Contact email and LinkedIn link: footer section
- Theme colors: CSS variables in `:root` and `html[data-theme="dark"]`
- Profile image behavior: script block (`profile-image` click handler)
- DevTools message text/styling: script block (`logDevToolsMessage`)

## Deployment

Because this is static, you can deploy to:

- GitHub Pages
- Netlify
- Vercel
- Any static file host

Upload all files in this folder and use `index.html` as the entry point.

### Analytics configuration

The `Alper Semerci Portfolio` GA4 property uses the Measurement ID configured once in the `measurementId`
field near the top of `analytics.js`.

The analytics module only loads the Google tag on `alpersemerci.com` and `www.alpersemerci.com`, and only after
the visitor accepts analytics. Local development does not send analytics traffic.

Tracked portfolio events:

| Event | Purpose |
| --- | --- |
| `contact_click` | Email contact intent; mark this as the sole GA4 key event |
| `select_content` | Homepage case-study selection |
| `pdf_print` | Use of the portfolio PDF/print control |

GA4 Enhanced Measurement supplies page views, scrolls, engagement, and outbound link clicks.

### Canonical domain and `www` redirect

The repository's `CNAME` file keeps `https://alpersemerci.com/` as the canonical GitHub Pages domain.
To make `https://www.alpersemerci.com/` redirect to the canonical apex domain, add this DNS record with the domain provider:

| Type | Host | Value |
| --- | --- | --- |
| `CNAME` | `www` | `alper-proteams.github.io` |

Point the `www` record directly to the GitHub Pages default domain, not to `alpersemerci.com`.
Once DNS has propagated and GitHub Pages has provisioned HTTPS for both hosts, GitHub Pages automatically redirects `www` to the apex domain.

## Credits

Built with Codex and OpenAI.
