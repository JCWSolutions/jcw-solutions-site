# jcw.solutions

Website for JCW Solutions (a trading name of JCW Digital Ltd), served by GitHub Pages at https://jcw.solutions.

## How it's organised

| Path | What it is |
| --- | --- |
| `index.html`, `freeday/`, `appealify/`, `privacy/`, `404.html` | The built pages GitHub Pages serves. Don't edit these by hand. |
| `assets/` | Stylesheet, favicon, Freeday icon and app screenshots (JPEG, light and dark). |
| `source/pages/` | Page templates. Edit these. |
| `source/config.py` | Details used on several pages: company name, number, registered office, emails, policy date. |
| `source/build.py` | Builds the pages from the templates into the repository root. |

## Design

Since December 2026 the site uses a quiet, system-native look (`assets/site.css`):

- Type: the device's own system font (San Francisco on Apple devices), no web fonts.
- Colours: white and light grey (#F5F5F7) sections with near-black text (#1D1D1F) and one blue for links and buttons; black and dark grey in dark mode.
- Components: grouped lists in the style of iOS Settings, plain tiles, a "where your data lives" breakdown card, a scrolling screenshot gallery, and expandable FAQs.
- No JavaScript, cookies or third-party requests.
- Voice: first person ("I") on consultancy pages; "we" in legal pages, where the company is speaking.
- The Freeday icon in `assets/` comes from the app (`Finances/Assets.xcassets/AppIcon.appiconset`).

## Updating the site

1. Edit a template in `source/pages/` or a value in `source/config.py`.
2. Run `python3 source/build.py --release`. It refuses to build if any `[TO CONFIRM]` placeholder is left.
3. Commit and push. GitHub Pages publishes within a few minutes.

## Screenshots

The Freeday screenshots in `assets/shots/` come from the app's demo mode (fictional data). The `ci/site-screenshots` branch in the `freeday-financekit` repo builds the app on a GitHub macOS runner and commits fresh screenshots to its `site-screenshots-output` branch. Convert them to 600×1304 JPEG (`sips -z 1304 600 -s format jpeg -s formatOptions 68`) and replace the files in `assets/shots/`. The current set (20 December 2026) is from Freeday 1.0 (53), taken in demo mode on an iPhone 17 Pro Max simulator on the Mac, with the same demo-data patches as the CI run.

The Appealify screenshots in `assets/shots/appealify/` were taken in the iOS Simulator with fictional example tickets (December 2026), converted the same way.

## Hosting

- DNS: GoDaddy. Four A records for `@` point to GitHub Pages (185.199.108–111.153), and `www` is a CNAME to `jcwsolutions.github.io`.
- HTTPS is enforced in the repository's Pages settings.
- The site sets no cookies and loads nothing from third parties, as the website privacy notice states. Keep it that way, or update the notice.
