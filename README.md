# Karanbir Singh · Digital profile

AveFold Software Engineer Practical Assignment

A responsive profile card for Karanbir Singh, Software Engineer and Full-Stack Developer. The card displays Java, React.js and SQL alongside the monogram and tagline. **Explore My Projects** opens a five-project portfolio.

## Open locally

Double-click `index.html` in a modern browser. The page is self-contained and works offline apart from the two external websites. No packages, build step, backend or API keys are needed.

For local HTTP testing, run `python -m http.server 8000 --bind 127.0.0.1` from the project folder and open [the local site](http://127.0.0.1:8000/). Browser storage policies for local files can vary.

## Features and implementation

- HTML5, embedded CSS, vanilla JavaScript, system fonts and inline SVG. The design uses obsidian, navy, champagne gold, ivory and muted silver with translucent surfaces and subtle lighting.
- The theme follows system changes until a manual selection is saved in localStorage under `ks-theme`. Switching still works for the current page when storage is unavailable.
- The native modal dialog has a scrollable results area, five filters, technology badges and secure external links. The intrusion detection system appears in both AI and Cybersecurity.
- Tab and Shift+Tab cycle within the open dialog. Escape, the close button and clicks on the backdrop dismiss it and restore focus. Visible focus outlines, status announcements and reduced-motion styles support keyboard and assistive technology users.

## Customize

- Replace the span inside `.monogram` with `<img src="portrait.jpg" alt="">` and place the image beside the HTML file. The image is decorative because the name already appears in the heading. Use an embedded data URL to keep the page in one file.
- Edit `skills` to update the three visible profile badges.
- Edit `projects` for descriptions, categories, filters and technologies. Set each optional `github` field to an HTTPS GitHub repository address with an owner and repository name. Blank or malformed addresses are hidden. Validation checks the URL format only. Verify access before publishing.

## Static deployment

Commit `index.html` and `README.md` at the repository root. For GitHub Pages, publish from the root of the main branch. For Vercel, import the repository as a static site using the root directory with no build command. No environment variables are needed.

## Checks performed

Playwright drove headless Chromium against the local HTML file. The checks used dark mode with motion enabled and light mode with reduced motion enabled, plus simulated system preference changes.

| Check | Observed result |
| --- | --- |
| First load, system changes, keyboard switch and page refresh | Both initial themes and saved overrides worked |
| Showcase | Opened, locked background scrolling and closed via Escape, close button and backdrop |
| Keyboard | Initial close-button focus, forward and reverse focus wrapping, and return to the opener worked |
| Filters | All 5, Full-Stack 1, AI 3, Developer Tools 1, Cybersecurity 1 |
| External links | Both Visit Website links opened the expected live sites in new tabs. No repository links appeared |
| Layout | No horizontal overflow, toggle overlap or collapsed-page scrolling at the tested sizes |
| Browser diagnostics | No page exceptions or console errors on the profile page |

Viewport sizes in CSS pixels were 320×568, 375×667, 390×844, 480×800, 768×1024, 1024×768, 1280×800, 1920×1080 and 2560×1440. Screenshots were inspected for spacing and readability. Project results scroll when needed.

Representative text contrast calculations gave at least 5.43:1 against light and dark card backgrounds (#F5EEE2 and #252B39) and 8.71:1 for dark text against the darker gold button stop. These are palette samples, not a full accessibility audit.

The modal backdrop was simplified and ambient motion paused during the showcase. During a 600 ms opening sample the largest observed frame gap changed from about 367 ms to 117 ms in headless Chromium. This short sample still showed uneven timing and does not establish smooth performance on physical devices. The reduced-motion run reported no active animations.

## Remaining manual checks

Check normal-speed animations, touch scrolling, browser zoom, screen-reader output and native focus behavior on physical iOS and Android devices, Safari and Firefox. Repeat navigation and storage checks on the deployed URL.
