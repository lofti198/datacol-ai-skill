---
name: datacol
description: Build, fix and check Datacol web scraper campaigns (.par files). Use when the user mentions Datacol, a .par campaign, a parser that stopped collecting data (empty fields, wrong price, no links, 403, captcha), wants a new campaign for a site, or needs a C# field/loader/export plugin for Datacol. Works with the .par XML directly.
---

# Datacol campaigns (.par)

Datacol is a Windows desktop web scraper. One scraping job is a **campaign**, saved as a `.par` file. A `.par` file is plain XML (UTF-8, root element `RunningCampaignSettingsParser`). You can read and edit it as text, and the user opens it in Datacol to run it.

The user is usually not a programmer. Talk in plain language, give exact click paths or exact file edits, and keep the explanation short.

## Ground rules

1. Always save campaigns with the `.par` extension, never `.xml`, even though the content is XML.
2. Before editing an existing campaign, make a copy (`name.before-fix.par`) or save the result under a new name (`name-fixed.par`). Never silently overwrite the user's only copy.
3. Keep the XML valid. Escape `<`, `>`, `&` inside values (`&lt;`, `&gt;`, `&amp;`). Do not reorder or drop elements you do not understand: Datacol expects the full structure. Change only the nodes you need.
4. Never invent selectors. Look at the real page HTML first (ask the user for the page source, a saved HTML file, a screenshot or the URL; if you have a browser or HTTP tool, fetch the page yourself). Note that what a plain HTTP request returns can differ from what the browser shows (JavaScript, anti-bot pages).
5. Do not put passwords, proxy credentials or license data into chat output. If a campaign needs them, tell the user which field to fill in Datacol.
6. After any change, tell the user exactly how to check it in Datacol (which test button, which URL), and what result to expect.

## Datacol settings folder: start there

Datacol keeps everything in `%APPDATA%\Datacol7-64` (usually `C:\Users\<name>\AppData\Roaming\Datacol7-64`):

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
| `des` | Экспорт | Excel / CSV (custom format) / MySQL / WordPress / plugin export, file names, FTP upload |
| `dbs` | Основные / Очередь | Limits, retries, valid/invalid page regexes, queue and history behaviour |
| `dynamicPluginEngineSetting` | Плагины | Campaign-level C# plugins: link processing, pre-export, finish, page load, proxy load |
| `ThreadNumber`, `WaitingTime` | Основные | Threads and pause between requests (ms) |

Details for every important field: `references/par-format.md`. Plugins: `references/plugins.md`. Typical breakages: `references/troubleshooting.md`. A complete working example: `examples/example.par`. Moving from Datacol 7 to Datacol 8 (install, license, campaign transfer, what does not move, DLL plugins as a paid service): `references/migration-dc7-to-dc8.md`.

## How Datacol walks a site

1. Loads start URLs (`dns/StartingUrlsList`).
2. On each loaded page it collects links only inside link areas (`dns/GatherLinksAreaXPathes`, XPath) if they are set, otherwise from the whole page, then filters them (`PageUrlToGatherLinksFromMatchRules`, `NaviLinkFilter`) and puts them in the queue. `GatherLinksMode=in` keeps it on the same domain.
3. A page is a **data page** if its URL passes `ddgs/PageUrlToGatherDataFromMatchRules` (and the code rules). On data pages fields are extracted.
4. `ddgs/RangesMode`: `ALL_PAGE` = one result row per page (product card). `AREAS` = the page is split by `RangeHarvestXpathes` into blocks, one row per block (listing with many items). In `AREAS` mode, fields with `FieldType=static` are taken from the whole page and repeated on every row (for example category name).
5. Each field: XPath (`Xpathes`) and/or regex (`CutStrings`, value is capture group 1 by default) -> tag handling (`TagsProcessingMode`) -> replaces (`FieldReplaces`) -> optional C# field plugin -> checks (`FieldNecessary`, `ValueNotEmpty`). If a necessary field is empty, the row is dropped.
6. Rows are exported (`des`).

## Workflow: new campaign for a site

1. Ask (only what is unknown): site URL, which section, which fields, output format (Excel, CSV, other), roughly how many items, does the site need login, does Datacol load it at all.
2. Get real HTML of: one listing/category page, one product page, the pagination links.
3. Start from `examples/example.par` (or the user's similar campaign) and change:
   - `dns/StartingUrlsList`: category URLs.
   - `dns/GatherLinksAreaXPathes`: XPath to product links and pagination links (for example `//div[@class='product-card']//a` and `//ul[@class='pagination']//a`).
   - link and data URL match rules: data only on product URLs (for example ExistStrings `/product/`), skip images and files.
   - `ddgs/DataFields`: one `DataField` per column. Copy an existing `DataField` node and change `DataFieldName`, `Xpathes`, `CutStrings`, `FieldReplaces`, `FieldNecessary`. Keep the URL field (`FieldType=spec`, `SpecValueType=URL`).
   - `ddgs/DataGatherTestingString` and `dns/LinkGatherTestString`: put a real product URL and a real category URL so the user can press the test buttons.
   - `des`: export type and file name.
4. Prefer stable selectors: ids, `itemprop`, `data-*` attributes, meaningful class names. Avoid long absolute paths (`/html/body/div[3]/...`) and auto-generated classes (`css-1x2y3z`, `sc-abc123`). Use `contains(@class,'price')` when the element has several classes.
5. If data is only in a JSON block inside the page (`<script>` with `__NEXT_DATA__`, `application/ld+json`, `window.__STATE__`), use a regex in `CutStrings` on the raw page code instead of XPath.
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

Datacol compiles small C# snippets inside the `.par` file. Use them only when XPath, regex and replaces cannot do the job (calculations, joining fields, custom page loading, filtering rows). Signatures, required DLLs and examples: `references/plugins.md`. When adding a plugin: set `<active>true</active>`, keep `namespace DatacolDynamicPluginNS`, class `DynamicPluginClass`, the exact method name, and add every needed DLL to `dllList` (for example `System.Data.dll` for `DataTable`/`DataRow`).

## What you cannot do from the file alone

- You cannot run Datacol. The user runs tests and sends back results, logs or screenshots.
- You cannot see what the site shows to the user's IP. If a page loads for you but not for the user (or the reverse), say so.
- License, activation and account issues are handled by Datacol support, not in the campaign.
