# ScreenStash

ScreenStash is a downloadable Tauri desktop application for Windows and macOS. It watches a user-selected screenshot folder, extracts text locally, and stores organized results in a local SQLite database.

## Install

Download the `.exe` or `.dmg` from the landing page or GitHub Releases. The distributed application does not require Python or a source checkout.

## Processing choices

- **Built-in offline engine:** Tesseract OCR plus local heuristics. It needs no account, model download, or network connection.
- **Gemma 3 or Llama 3.2:** optional local models run through Ollama. Install Ollama once from its official download page, select a model in Settings, then let ScreenStash download it locally.

ScreenStash accepts only loopback Ollama endpoints (`localhost`, `127.0.0.1`, or `::1`) so screenshot text cannot be sent to a remote Ollama server by configuration.

## Development

The React/Tauri UI lives in `desktop/`; Python is packaged only as the processing sidecar.

```powershell
cd desktop
npm ci
npm run tauri:dev
```

Run the Python tests with:

```powershell
python -m unittest tests/test_pipeline.py
```

## Website analytics (Google Tag Manager + Google Analytics 4)

The public landing page (root `index.html`) is served live at
**https://screenstash.onrender.com** (Render static site; there's also a GitHub
Pages workflow for the same root page) and loads **Google Tag Manager** container
**`GTM-K6X3VBF4`**. No app or screenshot data is sent; visitor analytics (page
views + enhanced measurement, plus the container's own first-party-data settings)
go to your Google Analytics property. See the container notes below.

What was added to `index.html`:

- The **official Google Tag Manager snippet** in `<head>` (loads
  `https://www.googletagmanager.com/gtm.js?id=GTM-K6X3VBF4`, pushes `gtm.start` +
  `gtm.js` onto `window.dataLayer`).
- A **`<noscript>` iframe fallback** (`https://www.googletagmanager.com/ns.html?id=GTM-K6X3VBF4`)
  immediately after `<body>`.

**No setup is required to collect data.** The `GTM-K6X3VBF4` container is already
configured to fire **Google Analytics 4** with measurement ID **`G-TKZSD97544`**
on every page view, plus enhanced measurement (scroll, outbound clicks, downloads,
forms, video, site search). Visitor counts appear in that GA4 property under
**Reports → Realtime / Acquisition** (active users, new users, sessions, page
views, traffic sources). To change what's tracked, edit the container at
**https://tagmanager.google.com** (container `GTM-K6X3VBF4`) and **Publish**; no
code change is needed.

**Container contents (verified from the live `gtm.js`):** one GA4 configuration
tag → `G-TKZSD97544`; enhanced measurement (page view, scroll, outbound click,
download, form, video, site search); "1P data" auto-collection of
email/phone/address (nothing to find on this static page, which has no forms);
email redaction on; **Google Signals disabled**. If you want to minimize data,
review/disable the 1P-data and enhanced-measurement tags in GTM and Publish.

**Deploy:** push to your `main` branch; Render redeploys
`https://screenstash.onrender.com` (auto-deploy, or trigger manually), and/or
re-run **Deploy Landing Page to GitHub Pages**. Verify in DevTools Network that
`gtm.js?id=GTM-K6X3VBF4` loads and `/g/collect` requests fire, or check GA4
Realtime.

Note that GA sets cookies and sends visitor data to Google. Given this site
markets a "no tracking" privacy stance, a transparent note is shown on the page.
If you target EU visitors, add cookie consent and Google Consent Mode, and
disclose analytics in your privacy policy. (The **app** itself is unaffected;
this is only on the marketing website.)

## Release

`.github/workflows/desktop-release.yml` builds the Windows installer and macOS disk image, packaging the Python processor as a sidecar. Production releases should be code-signed (and macOS releases notarized) before publishing.
