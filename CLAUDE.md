# Mind & Metric Media — Website Project Brief

## Project Overview
Static website for Mind & Metric Media (MMM), a specialist paid media agency from Auckland, New Zealand, live at https://www.mindandmetricmedia.co.nz and hosted on Vercel. Plain HTML and CSS, no build step and no framework.

The site has six English pages plus Two Cents articles, 1:1 Japanese (/ja/) and Korean (/ko/) mirrors, and one Chinese landing page each in Simplified (/zh-hans/) and Traditional (/zh-hant/). The owner pushes to GitHub himself; Vercel deploys on push.

The page-by-page copy lives in the HTML files, which are the source of truth. This brief holds the rules. Where an owner directive further down (Positioning rules, language sections) conflicts with an older line in Brand System, the owner directive wins: body copy says "we" (the About narrative says "I"), and the About page uses real photos rather than placeholders.

## File Structure
```
mmm-website/
├── CLAUDE.md                     (this file)
├── index.html                    (Home)
├── services.html                 (Services)
├── about.html                    (About)
├── two-cents.html                (Two Cents listing)
├── two-cents/*.html              (Two Cents articles, NO. 001, NO. 002, ...)
├── contact.html                  (Contact, with the enquiry form)
├── privacy.html                  (Privacy)
├── 404.html
├── ja/                           (Japanese mirror: same filenames, incl. two-cents/)
├── ko/                           (Korean mirror: same filenames, incl. two-cents/)
├── zh-hans/index.html            (Simplified Chinese landing page)
├── zh-hant/index.html            (Traditional Chinese landing page)
├── css/styles.css                (the only stylesheet, shared by every page)
├── js/site.js                    (closes the language menu on outside click or Escape)
├── brand/colors_and_type.css     (original brand token reference; not linked by pages)
├── images/                       (photos, banners, logo marks, favicons, og-card.png)
├── logos/                        (source logo and illustration files)
├── vercel.json                   (redirects)
├── sitemap.xml
├── robots.txt
├── llms.txt                      (plain-text site summary for AI assistants)
└── f47f5866c03098f9c46923b9dc6ae744.txt   (IndexNow key file; do not delete or rename)
```

## Tech Stack
- Plain HTML5 and CSS3. No frameworks, no npm, no build tools.
- One shared stylesheet, css/styles.css. Brand tokens are CSS variables at the top of that file. Do not inline styles where a class exists.
- Google Fonts: Platypi and Space Grotesk. Japanese, Korean and Chinese pages add Noto Sans/Serif JP, KR, SC or TC, switched by html[lang] through CSS variables.
- JavaScript is limited to small inline scripts (the contact form submit, the services switch-off calculator) and js/site.js.
- The contact form posts to Web3Forms with fetch. Form option values stay in NZD on every language version.
- Mobile responsive with CSS Grid and clamp(). The header nav collapses to a CSS-only hamburger (checkbox toggle).

---

## Brand System (read carefully — enforce strictly)

### Colours
| Token | Hex | Use |
|---|---|---|
| --midnight | #0D1B2A | Page background, dark panels |
| --signal | #F5F0E8 | Light panels, cards |
| --ink | #0D1B2A | Body text on light surfaces only |
| --gold | #F0B429 | Accent on dark backgrounds |
| --teal | #00C9B1 | Accent on light backgrounds |
| --slate | #6B7C93 | Captions, labels, metadata ONLY — never body text |
| --panel-dark | #132336 | Dark stat/info card backgrounds |

**Critical rules:**
- ONE accent per surface: gold on dark, teal on light. Never both on same panel.
- --slate fails WCAG AA for body text — use only for eyebrows, captions, card numbers.
- --midnight and --ink share the same hex but are semantically separate. Never use --midnight for text or --ink for backgrounds.

### Typography
- Display/Headlines: Platypi (Google Font) — sentence case, weight 600–700, tracking -0.01em
- Body/Labels/Buttons/Nav: Space Grotesk (Google Font) — weight 300–400 for body, 600 for labels/buttons
- Labels and eyebrows: UPPERCASE, tracking +0.15em
- Headlines: sentence case — NOT ALL CAPS (Platypi's letterforms carry the weight)

### Layout
- Default surface: midnight page background, signal panels on top
- Panel border-radius: 12px
- Panel border: 1px solid rgba(240, 180, 41, 0.25) — ghost gold on dark surfaces
- Button border-radius: 6px (rectangular, not capsule)
- Gold fill button on dark surfaces. Teal outline button on light surfaces.
- Section margin: 16px
- No gradients. No drop shadows. No blur. No glassmorphism.
- No box-shadow on any card or panel.

### Voice
- Institutional tone. "Mind & Metric Media" not "we" or "I".
- Metric-first language. No jargon without an outcome attached.
- Bullet points use — (em dash) only. No dots, arrows, chevrons.
- In prose, use em dashes sparingly: at most one per paragraph, and prefer
  periods, colons, or commas. Dense em dash use reads as AI-generated writing
  (owner directive, July 2026). This applies especially to articles.
- The content section is named "Two Cents" (business-casual, owner's choice) at
  /two-cents.html with articles under /two-cents/. Articles are numbered
  "NO. 001", "NO. 002", etc. Do not rename it back to Findings/Insights/Blog.
- No emoji anywhere. No exclamation marks anywhere.
- Credentials stated once, factually, near the top.
- No "data-driven", "unlock", "discover", "empower", "leverage", "strategic partner", "Auckland's best", "full-service".

### Photography
- No stock photography. No posed images. No AI-generated people.
- About page: use placeholder divs for Walker's award photos. Label them clearly with HTML comments: <!-- INSERT: [description of photo] -->
- If no real image, use a dark panel with the --slate colour and a text label.

---

## Header (all English pages)
- Left: logo mark (images/logo-mark-navy.png, alt="") plus the wordmark "MIND & METRIC MEDIA".
- Nav: HOME / SERVICES / ABOUT / TWO CENTS / CONTACT. Nav labels stay in English on the Japanese and Korean sites too.
- Right: the globe language menu (details.mmm-lang: EN, JP, KR, each linking to the same page in that language), then "BOOK A CALL →" linking to contact.html.
- Mobile: hamburger menu with the same links plus the CTA.

## Pages (current structure)
Eyebrow numbering: 01 Home, 02 Services, 03 About, 04 Two Cents, 05 Contact.

- **index.html (Home).** Order and visual rhythm are set in Positioning rules. Hero H1: "Paid media for businesses that are done guessing." Hero cards: the Google Honours award, 10+ years across FMCG and digital marketing, and "Small by design". Keep the page around 500 words.
- **services.html.** Hero "One question. Two ways in.", the switch-off calculator (spend slider, reported CPA against CPA after baseline), then the two ways in: Search Engine Marketing (Google and Bing, with the claimed vs incremental bar) and Consultation & Audit (Review, Brief, Decision). Then "How it works" (do not rewrite without the owner) and ten FAQ entries (including what programmatic advertising is and what CPA means), mirrored in FAQPage JSON-LD. Do not claim "no lock-in contracts" anywhere; Walker signs 6 to 12 month terms with the right clients.
- **about.html.** The H1 is "About Us" (会社概要, 회사 소개) and the hero does not name Walker (owner directive, Dec 2026); his name first appears in the opening line of the narrative. Then a first-person career narrative (FMCG, then New Zealand from 2021: search, Mindshare / GroupM Nexus, Digital Performance Director at WPP Media Australia & New Zealand), the "Who's running your account?" reveal, areas of expertise (four tiles), method (three points, kept general so no client work is disclosed), and awards with context plus the photo grid. The About page is not a CV: no dated job-by-job timeline.
- **two-cents.html and two-cents/.** Walker's articles, numbered NO. 001, NO. 002 and so on, each with a byline and date.
- **contact.html.** "Start with a question", the free 30-minute intro call, "What happens next" (intro call, audit, written brief), and the enquiry form (name, email and message required; company, monthly spend and main market optional).
- **privacy.html.** Formal tone in every language. Keep it short and plain (three sections: contact form, cookies and ads, your rights), with no em dashes (owner directive, Dec 2026). Do not explain how each tool works. It must still say that OpenAI may receive a hashed name and email address from the contact form. It must also name Meta, say that third parties collect information here and on other sites to measure and target ads, and link to ad opt-outs (Meta Business Tools Terms). Every page with the Meta Pixel needs a link to the privacy page. Meta gets no contact details: keep automatic advanced matching off, or update this page first.

## Footer (all English pages)
- Logo mark (images/logo-mark-gold.png, alt="") plus the wordmark.
- Nav: HOME / SERVICES / ABOUT / TWO CENTS / CONTACT / PRIVACY / LINKEDIN (the company page, https://www.linkedin.com/company/mind-and-metric-media/).
- Email: enquiries@mindandmetricmedia.co.nz.
- Tagline (wording in Positioning rules), each sentence in a nowrap span.
- Legal line: "Auckland, New Zealand — © 2026 Mind & Metric Media Limited". No award years.

---

## Global Don'ts — Enforce on Every File
- No box-shadow anywhere
- No gradients anywhere
- No blur or glassmorphism, except the deliberate face blur on the IAB group photo
- No capsule buttons (border-radius max 6px on buttons)
- No gold and teal on the same panel
- No emoji
- No exclamation marks in any copy
- No --slate as body text colour
- No stock photography or placeholder image services
- No inline styles where a CSS class exists
- All external links open in a new tab (target="_blank" rel="noopener")
- Never name Walker's past employers' overseas clients, and never describe white-label work.

---

## Responsive Behaviour
- Main mobile breakpoint: 768px. Below it, grids collapse to one column, hero cards stack below the headline and the header switches to the hamburger.
- The home over-claim chart shows its legend at 1024px and below, where segment labels no longer fit.
- Font sizes use clamp().

---

## SEO, AEO and deployment
- Every page has a canonical URL, hreflang alternates (en, ja, ko, x-default; the Chinese pages add zh-Hans and zh-Hant), Open Graph tags and JSON-LD. The organisation is a ProfessionalService with @id https://www.mindandmetricmedia.co.nz/#organization, foundingDate 2026, and sameAs pointing to the LinkedIn company page. Walker is a Person with @id https://www.mindandmetricmedia.co.nz/about.html#walker-zhao, linked to the organisation as founder. There is no office address in the schema.
- vercel.json holds the redirects: extensionless URLs to .html, /index.html to /, /findings to /two-cents, and /zh to /zh-hans/.
- sitemap.xml lists every indexable page (26 URLs). When a page changes, update its lastmod.
- llms.txt summarises the site for AI assistants. Update it when positioning, services or pages change.
- After each push, submit the changed URLs (and sitemap.xml) to Bing through IndexNow using the key file at the site root. Google reads the sitemap through Search Console (domain property). Request indexing in Search Console only for new pages or major changes.

## Japanese site (/ja/)

Every English page has a 1:1 Japanese mirror under /ja/ with the same filename (articles under /ja/two-cents/). When an English page or article is added, or its content changes, update its Japanese counterpart, the hreflang links on both, and sitemap.xml (see "Syncing English edits to other languages" below for what counts as a content change). Japanese style is young, local and business casual (owner directive, Nov 2026): relaxed です・ます everywhere, including Two Cents articles (first person 私); do not address the reader as 貴社 or 御社 (use あなた/チーム or drop the subject); header nav stays in English (HOME, SERVICES, ABOUT, TWO CENTS, CONTACT); use practitioner terms (CV数, 管理画面のCPA, 実質CPA, 指名検索, 部分一致, インクリメンタリティ（増分効果）検証), but follow the jargon rule under Positioning rules: gloss each term in plain Japanese on its first use on a page, e.g. インクリメンタリティ（広告があったからこそ増えた売上）. Only the privacy page stays formal. Agency-internal English loanwords read wrong to Japanese business owners (feedback from a Japanese reader, Dec 2026): do not use シニア or ジュニア for experience level (シニア reads as elderly); write 経験豊富な, or 経験の浅い担当者 for junior. Use アカウント only for an ad platform account (広告アカウント, the Google 広告 account), never in the agency sense of a client; for clients write お客様 or 広告主, or rephrase. In body copy write 買い付け, not バイイング (meta, JSON-LD and FAQ answers may keep バイイング), and 料金, not フィー. Budgets on Japanese pages are shown in yen (see the currency rule under Positioning rules). The header language menu is a globe icon (details.mmm-lang) that opens a list of languages; each item links to the same page in that language. To add a language (e.g. Korean), add a list item to the menu on every page, a /ko/ mirror, and matching hreflang links. js/site.js closes the menu on outside click or Escape.

## Korean site (/ko/)

Same rules as the Japanese site: a 1:1 mirror under /ko/ with the same filenames, hreflang en/ja/ko/x-default on every page, and a KR item in the globe language menu. Korean style is young, local and business casual (owner directive, Nov 2026): site pages use 해요체 (Toss-style), Two Cents articles use 한다체 with short sentences; do not write 귀사 (use 여러분 or name the thing directly); header nav stays in English; keep word-break: keep-all; use practitioner terms, glossed on first use per the jargon rule under Positioning rules (검색광고, 매체 리포트 기준 CPA, 실질 CPA, 브랜드 키워드, 확장검색, 실적 최대화(P-MAX), 어트리뷰션, 게재 위치, 증분 효과(인크리멘탈리티) 측정, 소재). Only the privacy page stays formal (합니다체). Agency-internal loanwords (checked Dec 2026): do not use 시니어 or 주니어 for experience level, because in everyday Korean 시니어 usually means older people; write 경험 많은 and 경험이 적은 담당자. Use 계정 only for an ad platform account (광고 계정), never in the agency sense of a client; write 고객사 or rephrase. Write 영업 권유, not 영업 피칭. In body copy prefer 구매 / 매체 구매 over 바잉 (meta, JSON-LD and FAQ answers may keep 바잉). Privacy page title is 개인정보처리방침. Meetings are in English and the contact page says so.

## Syncing English edits to other languages (owner directive, Nov 2026)

The Japanese, Korean and Chinese pages are written natively for each language, not translated line by line. Localise examples too (owner directive, Dec 2026): a market example on a Japanese or Korean page uses Japanese or Korean regions, holidays and currency, not Auckland or New Zealand ones. Decide per edit:

- Sync when the English content changes: services offered, prices, budgets or other numbers, positioning (for example which markets we focus on), claims about the team or founder, or a section, FAQ entry or paragraph added or removed. Rewrite the change natively in each language and check the result reads naturally.
- Do not sync when the English edit only fixes English tone, grammar or wording (clipped sentences, unclear pronouns, passive voice, repeated words). The other languages were polished on their own terms, and re-translating them for an English style fix tends to introduce new problems.
- If unsure whether an edit is content or style, list it for the owner and ask.

## Positioning rules (owner directives, Nov 2026)

- Never show years next to awards or award photos (Google Honours, IAB). Dated awards look stale over time.
- Positioning line: "Not Auckland's best. Not full-service." MMM are paid media specialists (planning, buying, measuring) and proud of the narrow focus. Do not use the trade term "media activation" in client-facing copy.
- Built in New Zealand, fluent in Asia-Pacific, working with advertisers worldwide. Never name overseas clients or employers; that work is white-label.
- Say "a small team of experienced agency experts" (owner directive, Dec 2026). Do not call team members "specialists": it reads as a junior job title. "Specialist agency" is fine for the company. Do not name team members other than Walker for now.
- Scope (owner directive, Nov 2026): MMM buys all digital media, including social (Meta, TikTok, LinkedIn and others). Paid search and programmatic are the strengths and the only channels the site highlights. Never say or imply that MMM does not run social or another digital channel; when asked, say yes and name search and programmatic as the specialism.
- Do not add PDOOH, case studies or a For Agencies page to the site. Those stay in the pitch decks (employer sensitivity).
- Client contact email on the site is enquiries@mindandmetricmedia.co.nz.
- English home page order: Hero, The Question, The Problem, The False Fix, The Standard, How We Work, Start Here. Japanese and Korean pages sync after the English version is approved.
- The 30-minute call is a free intro call, not a diagnosis. The audit is the diagnosis and ends in a written brief. Primary CTA label: "BOOK A FREE INTRO CALL". Home page rhythm: keep each block a different shape (struck-through claims, platform over-claim chart (claims add up to more than actual orders) plus three problem tiles, chimp image, stat block, 2x2 how-we-work tiles, You + Us + The market formula, one-line CTA). Do not reuse the services page visuals (claimed vs incremental bar, switch-off curve) on the home page. Keep the home page around 500 words; detail belongs on services and contact. Japanese CTA: 無料相談を予約する. Korean CTA: 무료 상담 예약하기. 広告診断 / 광고 진단 refers only to the audit, never to the call.
- Footer carries the tagline "Built in New Zealand. Fluent in Asia-Pacific. Working with advertisers worldwide." on every page (JA: ニュージーランド発。アジア太平洋に強く、世界中の広告主と。 KO: 뉴질랜드에서 시작해, 아시아태평양에 강하고, 전 세계 광고주와 함께해요.).
- Voice: body copy says "we" (the About narrative says "I"). Third person "Mind & Metric Media" stays in FAQ answers, meta, JSON-LD and llms.txt, where AI answers need an explicit subject. Say "the people you meet run your accounts" once, in How We Work; do not repeat it on other pages.
- Type scale and side padding are site-wide (main-level rules in styles.css). Do not add one-off heading sizes or section paddings.
- Vertical spacing inside a block: 12px (mt-sm) between related lines, 24px (mt-md) between separate elements and list items, 40px above a subhead on long-form pages (articles, privacy). Grid gutters and gaps between blocks are 16px. The home hero keeps its own larger spacing. Light sections and dark panels both use 40px padding. Spacing utilities (mt-sm, mt-md, mt-lg) always override component margins.
- Jargon (owner directive, Nov 2026): readers include business owners, not only marketers. Keep industry terms (CPA, incrementality, programmatic, attribution, baseline, retargeting, DSP, FMCG and their Japanese, Korean and Chinese equivalents, e.g. 品牌词, 再营销, ROAS) because they help search and AI relevance, but explain each one in plain words, usually in brackets, the first time it appears on a page. Later mentions on the same page use the term alone. FAQ answers, meta, JSON-LD and llms.txt keep the terms. MMM is never replaced.
- Text styles: body text is one style everywhere (Space Grotesk 1.05rem, weight 400, line height 1.6; ink at 75% on light, signal at 75% on dark), including card text, bullet lists, page-hero subtitles and chart notes. Small text has two styles only: uppercase labels at 0.72rem (or the 0.75rem eyebrow) and captions at 0.85rem. No inline font sizes in HTML.
- SEO meta: page titles at most 65 characters, meta descriptions 50 to 160 characters (Bing Webmaster Tools flags anything outside this). The header and footer logo marks keep alt="" because the wordmark text sits next to them.
- Currency: the Japanese site shows yen and the Korean site shows won, at rounded planning rates of 90 JPY and 750 KRW per NZD (live rate 28 Nov 2026: 87 and 730). Budgets read "およそ" / "약". The GOOGL stat block stays in US dollars and says US$. The contact form option values stay in NZD so enquiries arrive in one currency.

## Chinese landing pages (/zh-hans/, /zh-hant/)

- One landing page each, not a mirror of the site, and not listed in the globe menu. It is for outreach, LinkedIn and Chinese search. The header has a 简 / 繁 / EN switch and the contact form sits on the page.
- Audience: Chinese-speaking and Asian brands advertising in New Zealand, Australia and Asia-Pacific. Say 华人品牌 / 亚洲品牌, never 中国品牌.
- Politically neutral wording: say 中文 / 可以用中文沟通, never 普通话 or 国语. Time zones name 中国大陆、台湾、香港和新加坡 together. Budgets are in US dollars with NZD in brackets.
- Simplified uses mainland marketing terms (出海, 投放审计, 再营销, 程序化, 新西兰). Traditional is localised for Taiwan and Hong Kong, not converted: 拓展海外市場, 廣告帳戶健檢, 再行銷, 程式化, 品牌關鍵字, 紐西蘭, 數位, 行銷.
- No Chinese name and no WeChat on the page. Same tone as the main site: direct, specific, no agency clichés.
