# WebUtilityStudio — Extension & Web Standard

Unified engineering, UI, privacy, and publishing standard for all current and future **WebUtilityStudio** Chrome Manifest V3 extensions and GitHub Pages documentation sites.

---

## 1. `<slug>-privacy` Repository Checklist

Every extension documentation site hosted under `https://webutilitystudio.github.io/<slug>-privacy/` MUST include all 9 files on the `main` branch:

| File | Purpose |
| :--- | :--- |
| `index.html` | Product landing page, core capabilities, 3-step guide, FAQ, and valid JSON-LD (`SoftwareApplication` + `VideoObject` + `sameAs`). |
| `privacy.html` | Styled HTML Privacy Policy (Light/Dark parity with `index.html`) linked from header, CTA, footer, and Chrome Web Store dashboard. |
| `support.html` | Dedicated **Help, FAQ & Contact Support** page linked from CWS Support URL, website nav, and extension `Feedback` footer (zero `uninstall` mentions). |
| `uninstall.html` | Zero-tracking exit survey page reserved strictly for `chrome.runtime.setUninstallURL`. |
| `PRIVACY.md` | Canonical Markdown mirror of the Privacy Policy. |
| `llms.txt` | Clean plain-text summary of capabilities, privacy guarantees, and official links for AI assistants. |
| `robots.txt` | Explicitly allows search engines and AI crawlers (`GPTBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, `*`) + declares `Sitemap:` URL. |
| `sitemap.xml` | Lists the root URL (`/`), `privacy.html`, `support.html`, and `uninstall.html`. |
| `.nojekyll` | Empty marker file ensuring GitHub Pages serves static files directly without Jekyll processing. |

---

## 2. Chrome Side Panel UI Standard

Every Chrome extension built by WebUtilityStudio MUST follow a single Side Panel chrome layout:

- **Unified Header Bar:**
  `[36px Square Rounded Brand Icon + Extension Title]` on the left, followed by icon buttons on the right:
  `? (Help / Welcome)` | `Theme (Light / Dark)` | `Settings`
- **Unified 2-Row, 6-Link Footer:**
  - **Row 1:** `Website` · `Privacy` · `Feedback`
  - **Row 2:** `YouTube` · `More Tools` · `Rate ★`
- **Themes & Contrast:** Full Light and Dark theme parity with WCAG AA+ contrast on all primary CTAs and badges.
- **54 Chrome Web Store UI Locales:** Localized across all 54 CWS languages with automated overflow/truncation checks so no button, tab, select, or `PRO` badge clips.

---

## 3. Link, Media & Versioning Hygiene Rules

1. **No Hardcoded Version Numbers on Public Web Pages:**
   - NEVER hardcode extension version strings (`v1.0.1`, `v1.1.0`, `Version 1.1.0`, `Extension Version: ...`, or JSON-LD `"softwareVersion"`) into `index.html`, `privacy.html`, `uninstall.html`, or `PRIVACY.md`.
   - Use timeless badges instead (e.g. `100% Local · Manifest V3 · Zero Tracking`, `100% Offline · Manifest V3`, `WebUtilityStudio · Manifest V3`).
   - Version numbers live exclusively inside extension `manifest.json`, `package.json`, git tags, and Chrome Web Store release notes.
2. **Canonical Full YouTube URLs Only:**
   - Always link videos using the full `https://www.youtube.com/watch?v=<ID>` format (NEVER short redirect links).
   - Always link the studio channel using `https://www.youtube.com/@webutilitystudio`.
   - Always add `target="_blank" rel="noopener noreferrer"` on external Chrome Web Store, YouTube, and cross-site links where appropriate.
   - `Watch Demo` / `Watch Demo Video` hero CTA buttons MUST link directly to `https://www.youtube.com/watch?v=<ID>` (not local `#` anchors or relative stubs).
3. **Metric Consistency:**
   - Keep language and capability counts (e.g. `54 languages`) consistent verbatim across `index.html`, `privacy.html`, `llms.txt`, and `webutilitystudio.github.io/index.html`.

---

## 4. Studio Showcase Card Parity (`webutilitystudio.github.io`)

Every product card on `https://webutilitystudio.github.io/` MUST have exact structural symmetry:

- **Tags:** Strictly **3 tags** (`Chrome Side Panel`, `100% Offline` or `100% Local`, `Manifest V3`).
- **Action Buttons:** Strictly **3 buttons**:
  1. `Chrome Web Store`
  2. `Docs & Privacy` (`https://webutilitystudio.github.io/<slug>-privacy/`)
  3. `Watch Demo` (`https://www.youtube.com/watch?v=<ID>`)
- **Footer:** Links to each product's `privacy.html` (not `.md`) and the studio `YouTube` channel.

---

## 5. Pre-Release Deployment Verification

After publishing changes to `main` across `<slug>-privacy` and `webutilitystudio.github.io`:

1. Wait ~45 seconds for GitHub Pages to finish building.
2. Verify `HTTP/2 200` on every URL (`/`, `privacy.html`, `support.html`, `uninstall.html`, `PRIVACY.md`, `llms.txt`, `robots.txt`, `sitemap.xml`).
3. Verify live HTML `href` values for `Watch Demo` / `Watch Demo Video` match `https://www.youtube.com/watch?v=...` and zero hardcoded version numbers appear on public pages.
