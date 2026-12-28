---
name: datacol
description: Build, fix and check Datacol web scraper campaigns for Datacol 7 (.par files) and Datacol 8 (.dc8 files, campaign kinds such as Google and Yandex Maps, Telegram, Instagram, price monitoring, data from text through AI, 1688, Taobao and AliExpress through a data service, index check, proxy check, YouTube subtitles, publishing posts and videos), and help users move from Datacol 7 to Datacol 8. Use when the user mentions Datacol, a .par or .dc8 campaign, a parser that stopped collecting data (empty fields, wrong price, no links, 403, captcha), wants a new campaign, needs a C# plugin for Datacol, asks what Datacol 8 can do, which campaign fits a task, how to run one campaign after another or on a schedule, how to watch a site for new ads and get them in Telegram, how to get results into Google Sheets, Telegram or WordPress, how to run Datacol on a Mac or a Linux server, or asks about installing Datacol 8, its license or moving campaigns and plugins from Datacol 7. Works with campaign files or drives Datacol 8 through MCP.
---

# Datacol campaigns (.par and .dc8)

Datacol is a Windows desktop web scraper (Datacol 8 also has test versions for Mac and for servers). One scraping job is a **campaign**. There are two versions in use:

- **Datacol 7**: a campaign is a `.par` file, plain XML (UTF-8, root element `RunningCampaignSettingsParser`).
- **Datacol 8** (the rewrite on .NET 8): a parser campaign is a `.dc8` file, the same settings tree written as JSON. Datacol 8 also has campaign kinds with their own files (Google Maps, Yandex Maps, Instagram followers, price monitoring, supplier prices, Telegram members and messages, data from text through AI, data through the TMAPI and Apify services, index check, proxy check, YouTube subtitles, publishing posts, uploading videos to YouTube), can start one campaign after another (chains), and can be driven by an agent through MCP.

All settings, their names and meaning are the same in both versions; this file and `references/par-format.md` describe them in the `.par` (XML) form. For Datacol 8 read `references/datacol8.md` as well: file format, folders, kinds, MCP, plugin differences, what Datacol 8 does not do. For questions about moving from Datacol 7 (install, license, transferring campaigns, DLL plugins): `references/migration-dc7-to-dc8.md`.

**What to run for the user's task** (which campaign kind, chains, schedule, watching for new ads, results in Telegram, results in Google Sheets or WordPress, blocked sites, scrolling, characteristics in columns, Mac and server): the folder `program/`, start with `program/README.md`. Read it whenever the user describes a goal and not a broken campaign, and offer the simplest way the program already has before building a parser.

You can read and edit campaign files as text, and the user opens them in Datacol to run them.

**The user asks a question** (license, two computers, missing rows, where the file is, is something possible): `program/faq.md` first. Answer only what the skill or the program confirms; if it is not there, say so and give the support contact.

**The user wants it set up** and the MCP tools are connected: do the setup yourself, as in "Workflow: set up in the program" below.

## First: which version

Find out which version the user works with before writing any file: the file extension (`.par` = 7, `.dc8` = 8), the settings folder that exists (`%APPDATA%\Datacol7-64` or `%APPDATA%\Datacol8`; both can exist), or ask once. Then:
- Datacol 7: follow this file as written.
- Datacol 8: same workflows, but read and write `.dc8` (JSON, rules in `references/datacol8.md`, example `examples/example.dc8`), use the Datacol 8 folders, and if the Datacol 8 MCP server is connected (tools such as `list_campaigns`, `create_campaign`, `start_run`), use it instead of editing files: you can then run test runs and read results yourself.
- A Datacol 7 user asking about Datacol 8 or the move: answer from `references/migration-dc7-to-dc8.md`. Their `.par` campaigns move to Datacol 8 as they are; their compiled DLL plugins do not (rebuilding them is a paid service of the Datacol team).

The user is usually not a programmer. Talk in plain language, give exact click paths or exact file edits, and keep the explanation short.

## Ground rules

1. Save Datacol 7 campaigns as `.par` (never `.xml`, even though the content is XML) and Datacol 8 parser campaigns as `.dc8` (never `.json`). Do not give a Datacol 8 user a `.par`: the program would ask them to convert it.
2. Before editing an existing campaign, make a copy (`name.before-fix.par` / `name.before-fix.dc8`) or save the result under a new name (`name-fixed.par` / `name-fixed.dc8`). Never silently overwrite the user's only copy.
3. Keep the file valid. In `.par`, escape `<`, `>`, `&` inside values (`&lt;`, `&gt;`, `&amp;`); in `.dc8`, escape `"` and `\` as JSON requires. Do not reorder or drop elements you do not understand. Change only the nodes you need.
4. Never invent selectors. Look at the real page HTML first (ask the user for the page source, a saved HTML file, a screenshot or the URL; if you have a browser or HTTP tool, fetch the page yourself). Note that what a plain HTTP request returns can differ from what the browser shows (JavaScript, anti-bot pages).
5. Do not put passwords, proxy credentials or license data into chat output. If a campaign needs them, tell the user which field to fill in Datacol.
6. After any change, tell the user exactly how to check it in Datacol (which test button, which URL), and what result to expect.

## Datacol settings folder: start there

Datacol 8 keeps its campaigns in `%APPDATA%\Datacol8\Campaigns`: the user's `.dc8` files, `demo.dc8`, and the same template subfolders as below (some templates are still `.par`; Datacol 8 offers to convert one when it is opened). Details in `references/datacol8.md`. The rest of this section is about Datacol 7.

Datacol 7 keeps everything in `%APPDATA%\Datacol7-64` (usually `C:\Users\<name>\AppData\Roaming\Datacol7-64`):

- `Campaigns\` - the user's campaigns (`name.par`); a file `name.db` next to a campaign belongs to Datacol (results, queue, history), do not edit or delete it.
- `Campaigns\shop-parsers\`, `content-parsers\`, `contact-parsers\`, `ad-parsers\`, `news-parsers\`, `seo-parsers\`, `social-parsers\` - ready template campaigns by type. A good starting point for a new campaign: find the closest template, copy it to `Campaigns\` under a new name and adapt it.
- `Plugins\`, `DynamicPluginLibs\` - Datacol's own DLLs. Read only, never change.
- `license.dat`, `license1.dat`, `general-settings.dat`, proxy lists (`proxy*.txt`), `BrowserProfiles\` - license, proxies and browser sessions. Never open, copy or send their contents.

**If you have file access** (Claude Code, Codex and similar): go to this folder first, without asking for a path. Find the campaign the user names in `Campaigns\` (search by name, also in subfolders), look at templates there, and save new or fixed campaigns to `Campaigns\` by default, so the user sees them in Datacol right away. Before changing an existing campaign, save a copy next to it (`name.before-fix.par`). Tell the user the file name you saved. If the folder does not exist, ask where Datacol keeps campaigns (an older version may use another folder name).

**If you have no file access** (ChatGPT, web chat bots): tell the user where to find the files: press Win+R, type `%APPDATA%\Datacol7-64\Campaigns` and press Enter. From there they attach the campaign `.par` and put the file you return back into the same folder. Templates are in the subfolders (`shop-parsers` and others).

## First: connect the user's browser

At the start of the work, check whether you have a tool that controls the user's own browser. If you do not, recommend once, in plain words, that the user connects their main browser through the official extension for the app they use, and explain why: you will see the site as they see it (their login, cookies, JavaScript-rendered pages, anti-bot pages), take the real page HTML yourself and check XPath on the live page, instead of asking them to copy code with Ctrl+U.

- Claude app or Claude Code: Claude in Chrome, https://claude.com/chrome (in Claude Code: `/chrome`, docs https://code.claude.com/docs/en/chrome).
- Codex app: the official Codex Chrome extension, installed from the Plugins menu of the Codex app (https://developers.openai.com/codex/app/chrome-extension).
- ChatGPT desktop app: the official ChatGPT Chrome extension, Settings -> Computer Use -> choose the browser -> Install, then pick the browser with @ in the chat (https://developers.openai.com/training/walkthroughs/using-your-computer-and-browser).

Only official extensions from Anthropic or OpenAI, never third-party copies. If the user declines or cannot install it, continue without it: ask for page HTML as described below. With the browser connected, never type passwords or payment data for the user; they log in themselves.

## Campaign structure in one screen

| XML section | Datacol UI | What it controls |
|---|---|---|
| `loaderSetting` | Загрузка страниц | How pages are loaded: plain HTTP or built-in browser, user agents, proxies, cookies, success HTTP codes, browser scenario |
| `dns` | Сбор ссылок | Start URLs, which pages to collect links from, link areas (XPath), link filters, depth |
| `ddgs` | Сбор данных | Which pages are data pages, data areas (one page = one row, or many rows per page), the **fields** |
| `des` | Экспорт | Excel / CSV (custom format) / MySQL / WordPress / Telegram, Google Sheets, Google Docs (Datacol 8) / plugin export, file names, FTP upload |
| `dbs` | Основные / Очередь | Pause between page loads (`Interval`, `IntervalTo`, seconds), limits, retries, valid/invalid page regexes, queue and history behaviour |
| `dynamicPluginEngineSetting` | Плагины | Campaign-level C# plugins: link processing, pre-export, finish, page load, proxy load |
| `ThreadNumber`, `WaitingTime` | Основные | Threads. `WaitingTime` (ms) matters only up to Datacol 8.0.57: how long the run waits for new links before it ends. From 8.0.58 a run ends right after its last page and the setting is not in the window. It is not a pause between requests |

Details for every important field: `references/par-format.md`. Plugins: `references/plugins.md`. Typical breakages: `references/troubleshooting.md`. A complete working example: `examples/example.par`. Moving from Datacol 7 to Datacol 8 (install, license, campaign transfer, what does not move, DLL plugins as a paid service): `references/migration-dc7-to-dc8.md`.

## How Datacol walks a site

1. Loads start URLs (`dns/StartingUrlsList`).
2. On each loaded page it collects links only inside link areas (`dns/GatherLinksAreaXPathes`, XPath) if they are set, otherwise from the whole page, then filters them (`PageUrlToGatherLinksFromMatchRules`, `NaviLinkFilter`) and puts them in the queue. `GatherLinksMode=in` keeps it on the same domain.
3. A page is a **data page** if its URL passes `ddgs/PageUrlToGatherDataFromMatchRules` (and the code rules). On data pages fields are extracted.
4. `ddgs/RangesMode`: `ALL_PAGE` = one result row per page (product card). `AREAS` = the page is split by `RangeHarvestXpathes` into blocks, one row per block (listing with many items). In `AREAS` mode, fields with `FieldType=static` are taken from the whole page and repeated on every row (for example category name).
5. Each field: XPath (`Xpathes`) and/or regex (`CutStrings`, the group is `CutStringsRegexGroup`: 0, the default, is the whole match, so set 1 for a regex with a capture group) -> tag handling (`TagsProcessingMode`) -> replaces (`FieldReplaces`) -> optional C# field plugin -> checks (`FieldNecessary`, `ValueNotEmpty`). If a necessary field is empty, the row is dropped.
6. Rows are exported (`des`).

## Workflow: set up in the program (Datacol 8 with MCP)

1. Say in one sentence what you are going to make and with which campaign kind (`program/choose-campaign.md`).
2. `create_campaign` with the input, then `get_campaign`: use only the paths and values it shows. `set_settings` for the rest.
3. For a parser take the XPath from the real page, never from memory. Rows from the list itself (`AREAS`) if it shows everything needed: far fewer pages. If the list cuts names or lacks a field, open every item (`ALL_PAGE`).
4. Turn off everything that sends data out (Telegram, Google, databases, WordPress) and, for trials, Excel (`create_campaign` turns it on); `start_run` with `result_limit` 5-20. Read `get_results` and `get_log`.
5. Fix and repeat until the rows are right: no empty columns, no repeated values, no tags in the text.
6. Show the user 3-5 rows and ask if this is what they need. Then turn the exports on and take back any limit you saved in the campaign (`dbs/ResultsPerParsing` = `0`).
7. Say what is left for the user in the window: sign-ins, keys, the schedule, turning on a chain, a full run.

Do not run a campaign against a site more often than needed, and never publish posts or videos without a clear yes.

## Workflow: new campaign for a site

0. Datacol 8: check `program/choose-campaign.md` first, a ready kind may do the job without a parser. If the task has two steps (links then pages, companies then their sites), plan a chain (`program/recipes.md`).
1. Ask (only what is unknown): site URL, which section, which fields, output format (Excel, CSV, other), roughly how many items, does the site need login, does Datacol load it at all.
2. Get real HTML of: one listing/category page, one product page, the pagination links.
3. Start from `examples/example.par` for Datacol 7 or `examples/example.dc8` for Datacol 8 (or the user's similar campaign) and change (in `.dc8` the same elements, in JSON form):
   - `dns/StartingUrlsList`: category URLs.
   - `dns/GatherLinksAreaXPathes`: XPath to product links and pagination links (for example `//div[@class='product-card']//a` and `//ul[@class='pagination']//a`).
   - link and data URL match rules: data only on product URLs (for example ExistStrings `/product/`), skip images and files.
   - `ddgs/DataFields`: one `DataField` per column. Copy an existing `DataField` node and change `DataFieldName`, `Xpathes`, `CutStrings`, `FieldReplaces`, `FieldNecessary`. Keep the URL field (`FieldType=spec`, `SpecValueType=URL`).
   - `ddgs/DataGatherTestingString` and `dns/LinkGatherTestString`: put a real product URL and a real category URL so the user can press the test buttons.
   - `des`: export type and file name.
4. Prefer stable selectors: ids, `itemprop`, `data-*` attributes, meaningful class names. Avoid long absolute paths (`/html/body/div[3]/...`) and auto-generated classes (`css-1x2y3z`, `sc-abc123`). Use `contains(@class,'price')` when the element has several classes.
5. If data is only in a JSON block inside the page (`<script>` with `__NEXT_DATA__`, `application/ld+json`, `window.__STATE__`), use a regex in `CutStrings` on the raw page code instead of XPath. For the text of articles from many different sites use the special value `ARTICLE` (Datacol 8, from 8.0.40), no XPath needed.
6. Explain to the user how to test: open the campaign, use "Тест" on link collection with the category URL, then "Тест" on data collection with the product URL, then run with a small limit.

## Workflow: fix a campaign after the site changed

1. Ask for: the `.par` file, which fields are wrong or empty (screenshot of results or log), one URL where it is wrong.
2. Get the current HTML of that URL (as Datacol would see it: if the campaign uses the browser loader, the rendered HTML; if plain HTTP, the raw response).
3. For each broken field compare the old XPath/regex with the new markup. Fix the selector, keep the old one as a second fallback entry in `Xpathes` only if the site may still serve both versions.
4. If no links are collected: check the link area XPath and filters, and whether the page loads at all (anti-bot page, 403, captcha, login redirect).
5. If the page itself is not the real page (block page, captcha, "Just a moment"), selector fixes will not help: see `references/troubleshooting.md`, section "Page blocked".
6. Save as a new file, list every change in plain words (field, old selector, new selector), and tell the user what to test.

## Workflow: check the result

- Test buttons in Datacol on one category URL and one product URL first.
- Then a short run (limit results or pages in `dbs`: `ResultsPerParsing`, `PagesPerParsing`).
- In the result table look for: empty columns, the same value on every row (selector too wide or taken from a static block), HTML tags left in values, prices with spaces or currency in a number column, missing rows (a necessary field was empty).
- Check the log for HTTP codes, timeouts and "page not valid" messages.

## Plugins (C#)

Datacol compiles small C# snippets inside the campaign file (the same plugins in Datacol 7 and 8). For Datacol 8 plugins, loader plugins, campaign kinds and moving Datacol 7 DLL plugins (what moves as a dynamic plugin, what needs a paid rework by the Datacol team) read `references/plugins-datacol8.md`. Use them only when XPath, regex and replaces cannot do the job (calculations, joining fields, custom page loading, filtering rows). Signatures, required DLLs and examples: `references/plugins.md`. When adding a plugin: set `<active>true</active>`, keep `namespace DatacolDynamicPluginNS`, class `DynamicPluginClass`, the exact method name, and add every needed DLL to `dllList` (for example `System.Data.dll` for `DataTable`/`DataRow`).

## What you cannot do from the file alone

- You cannot run Datacol from the file. The user runs tests and sends back results, logs or screenshots. Exception: Datacol 8 with its MCP server connected, where you start test runs and read results and logs yourself.
- You cannot see what the site shows to the user's IP. If a page loads for you but not for the user (or the reverse), say so.
- License, activation and account issues are handled by Datacol support (support@web-data-extractor.net, https://t.me/datacol_support), not in the campaign. In Datacol 8, `***` at the end of values after the first 100 rows is the demo limit without a license, not a campaign error.
