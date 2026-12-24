# AWT-website-embedd
Freelance website for electronic product development, written for customers:
end to end from the customer's problem through design, development, testing,
production and maintenance (remote updates, monitoring). English at `/`, Polish at
`/pl/` (switch in the top bar; first visit follows the browser language).

Static site, no build step at deploy time:

    index.html   page content (English text lives here) — the source for both languages
    i18n/pl.json Polish text, keyed by the `data-i18n` attributes in index.html
    pl/index.html GENERATED Polish page — do not edit by hand
    tools/build_pl.py generates pl/index.html
    content/services.json  text of the per-service pages (EN + PL)
    tools/build_services.py generates services/*/ (EN), pl/uslugi/*/ (PL)
                           and sitemap.xml — do not edit those by hand
    styles.css   styles
    main.js      theme toggle, language preference, background video, contact form
    privacy.html privacy policy (EN/PL, own small language switch)
    images/      project pictures (WebP): 4:3 (800, 1600 px) for phones,
                 "-wide" 16:9 (1600, 2400 px) for full-screen backgrounds;
                 placeholder-workshop.svg stands in for a missing photo
    video/       background videos (WebM + MP4, no sound) and their posters
    fonts/       self-hosted IBM Plex (Latin + Latin Extended), OFL licence
    og-image.png link preview image (1200x630)
    robots.txt, sitemap.xml
    favicon.svg

The contact form opens the visitor's mail client with a prefilled message to
the address in `main.js` (`EMAIL`) — no backend needed.

After changing `index.html` or `i18n/pl.json`, regenerate the Polish page and
commit both:

    python3 tools/build_pl.py
    python3 tools/build_services.py   # always run this one last

`build_services.py` also writes `sitemap.xml` with a `lastmod` date per page.
Dates live in `content/lastmod.json` and move only when a page's content
actually changes, so commit that file too. Service pages show the same date as
"Last updated". In `content/services.json` body text, `[text](s2)` links to
another service page by its key.

Each service has its own page (e.g. /services/production-testing/ and
/pl/uslugi/testowanie-elektroniki/), linked from the service blocks and footer
on the home page. Slugs live in `content/services.json`; changing one changes
the URL, so avoid that once the pages are indexed.

The Polish page has its own title/description (in `tools/build_pl.py`), and
both pages carry `hreflang` links so Google shows the right language.
Structured data (schema.org business info) is in the `<head>` of `index.html`.

### Pictures and videos

One picture is still a placeholder with a visible label: workshop and team
(`placeholder-workshop.svg`, About section). To put a photo in, save it in
`images/` as WebP, find the `PLACEHOLDER picture` comment in `index.html`,
change the `<img>` to the new file and add an `alt` text (`data-i18n-alt`),
and delete the `<p class="placeholder">` line under it. Then delete `ph.about`
from `i18n/pl.json` and run both build scripts.

Full-screen pictures are 16:9. Text covers the left side and the bottom, so
keep the subject to the right.

Background videos are `video/<name>.webm`, `.mp4` and `-poster.webp`. Keep them
short, silent and small. They do not play for visitors who prefer reduced
motion or save data.

- `hero`: Blender renders of the three project boards.
- `ets-test-en`, `ets-test-pl`: the ETS app (English and Polish interface)
  running its demo project on the simulated tester, sped up. The production testing page uses it too.

Service page backgrounds are set by `"image"` or `"video"` in
`content/services.json` (name without size and extension).

Run locally:

    python3 -m http.server 8765    # then open http://localhost:8765

Deploy: any static host (GitHub Pages, Netlify, Cloudflare Pages, nginx).

Live address: https://www.awt-embedded.com (also set in `index.html`,
`privacy.html`, `robots.txt`, `tools/build_services.py`).

Notes:

- Business name, NIP and address appear in the footer of `index.html`
  and in both language versions of `privacy.html`.
- If you add analytics or a form service later, update `privacy.html`.

## TODO

Tick items off on GitHub (task lists are clickable there).

### Search engines

- [x] Add the domain to Google Search Console (DNS TXT verification) and
      submit https://www.awt-embedded.com/sitemap.xml
- [x] PageSpeed Insights check (score 99)
- [ ] Bing Webmaster Tools: https://www.bing.com/webmasters → sign in →
      "Import from Google Search Console" → awt-embedded.com
- [ ] After 4–6 weeks, review Search Console queries (Skuteczność →
      Zapytania); rewrite titles/headings for terms with views but few clicks

### Positioning

- [x] Lead with testing of complex embedded systems on our own custom
      solution (ETS) as the differentiator — hero, home page `<title>` and
      meta description, EN + PL. Sell the outcome (every unit verified,
      results recorded), not how the hardware works.
- [ ] Aim copy at specific search terms:
  - EN: "embedded system testing", "electronics functional testing",
    "end-of-line test for electronics", "test station for electronics", "Zephyr firmware development",
    "OTA updates for embedded devices"
  - PL: "testowanie systemów wbudowanych", "stanowisko testowe do
    elektroniki", "testy funkcjonalne elektroniki", "testy produkcyjne
    elektroniki", "projektowanie elektroniki na
    zamówienie", "oprogramowanie STM32 / Zephyr"

### Content (EN + PL for everything)

- [ ] Expand each service page (now ~500 words) to 1,000+: step-by-step
      process, typical timelines, what the client provides, technologies,
      3–5 service-specific FAQs (`content/services.json`)
- [ ] Add photos of ETS, boards, workbench and team (home page: hero, ETS,
      projects, about; the about picture is a
      placeholder, see "Pictures and videos") with descriptive
      `alt` text
- [ ] Add client quotes (ask Omni3D, LemPro)
- [ ] 2–4 case study pages (sector only, no client names): problem,
      approach, result, photos of boards and fixtures
- [ ] Page for ETS: complex embedded system testing on our custom solution
      (what it verifies and what the client gets, no hardware internals)
- [ ] Optional: one technical article a month (e.g. "Planning end-of-line
      tests for an embedded product")

### Outside signals

- [ ] Google Business Profile (Maps / local results for Barlinek, Gorzów,
      Szczecin)
- [ ] Listings with identical name, address and phone: LinkedIn company
      page, Clutch, Kompass, Europages, Panorama Firm, pkt.pl, Polish
      electronics cluster lists
- [ ] Backlinks: ask partners (PCB fabs, assembly houses, distributors) and
      clients (Omni3D, LemPro) for a link or reference; publish an
      open-source tool or fixture design on GitHub that links to the site;
      guest article (e.g. Elektronika Praktyczna)

### On-site fixes

- [ ] Replace the automatic Polish redirect in `index.html` (`lang-redirect`
      script) with a "Wersja polska?" banner — Google advises against
      redirecting by language
- [ ] Add FAQPage structured data for the FAQ section (EN + PL)

### Analytics

- [ ] **Visitor analytics with GoatCounter** (free, cookieless, no consent
      banner needed). GitHub Pages provides no visitor stats.
  1. Sign up at https://www.goatcounter.com and pick a code
     (e.g. `awt-embedded` → dashboard at `awt-embedded.goatcounter.com`).
  2. Add before `</body>` in `index.html` and `privacy.html`:

         <script data-goatcounter="https://CODE.goatcounter.com/count"
                 async src="//gc.zgo.at/count.js"></script>

  3. Update "Cookies and tracking" in `privacy.html` (EN and PL), which
     currently says the site uses no analytics.
