# a11y.assist

Client-side React accessibility scanner UI and GitHub Actions CI workflow template.

## Features

- **URL Scan Simulation**: Accepts a target URL and deterministically generates an accessibility report (`generateScanResult` in [`a11y-assistant.jsx`](a11y-assistant.jsx)) across 11 WCAG 2.1 rules (`img-alt`, `button-name`, `color-contrast`, `label`, `heading-order`, `focus-visible`, `aria-required-parent`, `link-name`, `html-has-lang`, `tabindex`, `select-name`).
- **Score & Severity Breakdown**: Displays an overall `A11Y` score ring (`ScoreRing`) alongside counts for `critical`, `warning`, `info`, total violations, node count, and simulated scan time.
- **Interactive Issue Cards**: Filter issues by severity (`ALL`, `CRITICAL`, `WARNING`, `INFO`), inspect `BEFORE` vs. `SUGGESTED FIX` code snippets, copy fixes, and toggle a local `Preview Fix (Sandbox)` state.
- **CI / GitHub Tab**: Renders a copyable `.github/workflows/a11y-check.yml` template and sample PR check entries (`CIPanel`).

## Prerequisites & Installation

- Node.js and npm

```bash
git clone https://github.com/amarpatro08-dot/-A11y-assist.git
cd -A11y-assist
npm install
```

## Usage

```bash
npm run dev      # Start Vite dev server
npm run build    # Build production bundle
npm run preview  # Preview production build
```

Example: Start the dev server with `npm run dev`, enter a URL (or leave blank to default to `https://example.com`), and click **Run Scan** (or press `Enter`).

## Project Structure

- [`index.html`](index.html) — HTML entry page
- [`main.jsx`](main.jsx) — React root mount
- [`App.jsx`](App.jsx) — Root application component
- [`a11y-assistant.jsx`](a11y-assistant.jsx) — Scanner UI, deterministic issue generator, and CI panel
- [`index.css`](index.css) — Stylesheet
- [`package.json`](package.json) — Dependencies (`react`, `react-dom`, `vite`, `@vitejs/plugin-react`)
- [`vite.config.js`](vite.config.js) — Vite configuration

## Contributing & License

No license or contribution guide is defined in this repository.

## Needs Verification

- [`index.html`](index.html) references `<script type="module" src="/src/main.jsx"></script>`, while [`main.jsx`](main.jsx), [`App.jsx`](App.jsx), [`a11y-assistant.jsx`](a11y-assistant.jsx), and [`index.css`](index.css) sit in the repository root rather than a `src/` directory. Verify whether `vite` resolves the entry point or if files need to be moved into `src/`.
- Live Puppeteer / `axe-core` scanning is simulated in-browser; neither `puppeteer` nor `axe-core` is installed in [`package.json`](package.json).
- The `CI / GitHub` tab references `your-org/a11y-assistant-action@v1` and `.a11y-baseline.json`, neither of which exists in this repository, and the `Mark as Suppressed` button has no click handler.
- No `LICENSE` file or `"license"` field in [`package.json`](package.json) is present.
