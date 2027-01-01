# Typical problems and fixes

Always find out first: does the page Datacol loads contain the data at all? Ask the user to save the page code from Datacol (data test, or a `spec` field with `SpecValueType=PAGECODE`, or the page cache) and search it for a value that should be extracted (for example the product name). This splits every problem into "page is wrong" and "selector is wrong".

## Field is empty on all rows

- Markup changed: open the current page code, find the value, write a new XPath. Prefer `id`, `itemprop`, `data-*`, stable class names.
- Value is rendered by JavaScript: with the HTTP loader it is not in the code. Switch to the browser loader (`LoaderType=BROWSER`, in Datacol 7 also `UseCefsharpAsLoader=true`) or take the value from a JSON block in the page with a regex (`CutStrings`).
- XPath is right in the browser DevTools but empty in Datacol: DevTools shows the DOM after scripts and adds `tbody`; Datacol may see the raw HTML. Remove `tbody` from paths, check the raw code.
- The value is split across tags, for example price `132<span>,80 zl</span>`: take the parent element and remove tags (`TagsProcessingMode=REMOVE`), then clean with replaces.

## Wrong value (old price, value from another block)

- The XPath matches several nodes (old price and new price, a "similar products" block). Make it more specific (`//span[@data-price-type='final']`, `(//...)[1]`) or set `StaticFieldValueSelectMode` to `FIRST`.
- In `AREAS` mode, a field XPath starting with `//` may search the whole page instead of the block. Use a relative path (`.//span[@class='price']`) for fields inside blocks.

## Numbers with junk

Use `FieldReplaces`: `&nbsp;` -> nothing, currency text -> nothing, regex `[\s ]+` -> nothing, `,` -> `.` if the target needs a dot. Or a field plugin (see `plugins.md`).

## No links collected / campaign ends at once

- Link area XPath no longer matches: check `GatherLinksAreaXPathes` on the current category page.
- Filters too strict: `ExistStrings` in link or data match rules no longer match the new URL format (for example `/product/` became `/p/`).
- Pagination moved or became "load more" by JavaScript: add the page parameter to start URLs by formula (`?page=1..N`), or a browser scenario with scroll/click.
- Start URL redirects to the home page: the section needs login or the URL changed.
- `GatherLinksMode=in` and the site moved to another domain or `www`.

## Page blocked (403, 429, captcha, "Just a moment", "Access denied")

Symptoms: empty fields everywhere, HTTP 403/429 in the log, the saved page code contains a captcha or block text, only a few hundred bytes long.

- Lower `ThreadNumber` to 1-2 and set a pause between page loads: `dbs/Interval` = `3`, `dbs/IntervalTo` = `8` (seconds). `WaitingTime` is not a pause.
- Use the browser loader, keep JavaScript on. Datacol 8: then "Мой Chrome" or "Мой Chrome через расширение", where the user can answer a check.
- Use proxies (`UseProxy=true`, list of the user's proxies). Residential proxies help more than datacenter ones for strong protection.
- Add `InvalidRegexes` with block markers (`Just a moment`, `Attention Required`, `verify you are human`, `captcha`) and `ValidRegexes` with a marker of a real page (a footer id), set `ReputPagesToQueue=true` and `MaxQueueReputs` 3-10: blocked pages go back to the queue instead of producing empty rows.
- Remove 403/429 from `HttpCodesSuccess` if present: otherwise block pages count as success and are processed as data.
- Some sites cannot be scraped reliably without the user's own IP/browser. Say so honestly instead of promising a fix.

## Rows missing

- A field with `FieldNecessary=true` was empty on those pages. Leave it only on name/URL.
- `PageUrlToGatherDataFromMatchRules` excludes some product URLs.
- Limits in `dbs` (`ResultsPerParsing`, `PagesPerParsing`). The window shows only the last rows (`MaximumDemoResults`), all rows are in the file.
- History is kept between runs (`HandleHistoryAndQueue`): already processed URLs are skipped. Clear history or use a copy of the campaign for a full rerun.

## Garbled text

Update to 8.0.71 first: it takes the encoding named by the page. If that does not help, set `LoaderEncoding` (for example `windows-1251` or `utf-8`). For CSV export check `SaveWin1251` (Excel on Russian Windows opens cp1251 CSV correctly, UTF-8 without BOM shows garbage).

## Plugin does not compile

- Missing assembly in `dllList` (`System.Data.dll` for `DataTable`, `System.Core.dll` for LINQ).
- Not escaped `<`, `>`, `&` inside `sourceCode`.
- Method name or signature changed. Compare with `plugins.md`.

## Login-only sites

The campaign needs auth settings (`AuthMode`, cookies or a browser scenario that logs in). Ask the user to fill login and password in Datacol themselves. Without logged-in page code you cannot write selectors: ask for saved HTML of logged-in pages.
