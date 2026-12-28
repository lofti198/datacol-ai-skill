# Datacol 8 reference

Checked against version 8.0.57, 28 December 2026. Datacol 8 is the rewrite of Datacol 7 (.NET 8, Windows; test versions for Mac and for servers without a window: `../program/mac-and-server.md`). The scraping logic and the campaign settings are the same as in Datacol 7: every section and field of `par-format.md` exists in Datacol 8 with the same names and meaning. What differs is the file format, the folders, the campaign kinds, the browser engine and the way an agent can drive the program.

## How to tell which version the user has

- File extension: `.par` = Datacol 7 campaign. `.dc8` = Datacol 8 parser campaign. `.gmaps`, `.ymaps`, `.igf`, `.pmc`, `.spc`, `.ait`, `.ixc`, `.pxc`, `.tgm`, `.tgc`, `.yts`, `.ytu`, `.psc`, `.greviews`, `.tgs`, `.ytv`, `.ytc`, `.dataservice`, `.cfc` = Datacol 8 campaigns of other kinds (table below).
- Folder: `%APPDATA%\Datacol7-64` = Datacol 7, `%APPDATA%\Datacol8` = Datacol 8. Both can exist on one computer: Datacol 8 installs next to Datacol 7.
- Window: Datacol 8 asks to sign in (Google or a code by email) and shows the account email; Datacol 7 uses an activation code.
- If none of this is known, ask once: "Datacol 7 or Datacol 8?".

A `.par` file also opens in Datacol 8, but before it runs Datacol 8 offers to convert it to `.dc8`. So for a Datacol 8 user always give back `.dc8`.

## Folders

- `%APPDATA%\Datacol8\Campaigns\` - campaigns (the user can choose another folder in the program; then ask where). Subfolders `ad-parsers`, `contact-parsers`, `content-parsers`, `news-parsers`, `seo-parsers`, `shop-parsers`, `social-parsers` hold sample campaigns (`.dc8` or `.par`; a `.par` is converted when first opened or run), `demo.dc8` is the starter campaign.
- `name.db` next to a campaign: its queue and history (same tables as Datacol 7). Do not edit or delete.
- `%APPDATA%\Datacol8\settings.json` - program settings. `%APPDATA%\Datacol8\DynamicPluginLibs\` - DLLs for C# plugins. Read only.
- `%LOCALAPPDATA%\Datacol8-data\errors.log` - errors of the program; ask the user for it when the program showed an error window.
- `%LOCALAPPDATA%\Datacol8\current\Datacol8.exe` - the installed program.
- Never open, copy or send these files of `%APPDATA%\Datacol8`: `account.dat`, `license.dat`, `license-keys.xml`, `proxy-sets.dat`; and never files of the Google sign-in, AI keys or Telegram sessions, nor the browser profiles (`%APPDATA%\Datacol8\PickerProfile`, `%LOCALAPPDATA%\Datacol8-data\BrowserProfiles`). They hold the sign-in, license, proxies with passwords and site cookies. A campaign file can hold Telegram accounts, passwords and proxies too: do not print such lines in chat.
- Never edit a file of the other version: a Datacol 8 user's `.par` in the Datacol 7 folder stays as it is; make a `.dc8` in the Datacol 8 folder instead.

## The .dc8 file

The same settings tree as `.par`, written as JSON (UTF-8). Start from `examples/example.dc8` (the starter campaign of the program: laptops from the webscraper.io test shop).

```json
{
  "format": "datacol8-campaign",
  "version": 1,
  "root": "RunningCampaignSettingsParser",
  "settings": {
    "ThreadNumber": "3",
    "dns": { "StartingUrlsList": { "string": "https://example.com/catalog" } },
    "ddgs": { "DataFields": { "#items": [ { "DataField": { "DataFieldName": "Price", "Xpathes": { "string": "//span[@itemprop='price']" } } } ] } }
  }
}
```

Rules, exactly as the program reads them:
1. `"format": "datacol8-campaign"` is required, otherwise the file is refused. `"version"` must be 1. `"root"` is `RunningCampaignSettingsParser` for a parser campaign.
2. An XML element with text becomes a string: `<ThreadNumber>3</ThreadNumber>` -> `"ThreadNumber": "3"`. Keep values as strings (`"true"`, `"3"`); numbers and true/false typed without quotes are also accepted.
3. An element with children becomes an object keyed by child name.
4. When child names repeat (lists: several `string` in `Xpathes`, several `DataField`, several start URLs), the children go into `"#items"`, an array of one-key objects, in order: `"#items": [ { "string": "a" }, { "string": "b" } ]`. A list with one element may be written as a plain object (`{ "string": "a" }`), like in the example. A bare JSON array is an error.
5. Attributes are `"@name"` keys (browser scenario steps use `"@xsi:type"`), text next to attributes is `"#text"`.
6. Settings that are missing take the Datacol 7 default values, so a short file with only the needed settings is valid (the example has about 20 settings).
7. Comments and trailing commas are tolerated when reading, but keep the file clean.

Element names, values and meaning: see `par-format.md` (for example `dns/GatherLinksAreaXPathes`, `ddgs/DataFields/DataField/Xpathes`, `des/ExportExcel`). Copy the structure from there and write it in the JSON form above.

To give a campaign back to Datacol 7 the user exports it from Datacol 8 as `.par` (right click on the campaign, "Экспорт кампании...", type "Кампании Datacol 7 (*.par)").

## Campaign kinds

The full list with the task each kind solves is in `../program/choose-campaign.md`; the table below gives the root elements and setting names of the older kinds.

Besides the site parser, Datacol 8 has campaign kinds with their own window and file. Their files are XML with their own root element. Create them in the program ("new campaign", choose the kind) or through the agent tools below rather than by hand; then change the input and settings.

| Kind | File | Input (one per line) | Main settings | Needs |
|---|---|---|---|---|
| Организации из Google Maps | `.gmaps`, root `GoogleMapsCampaign` | `Queries`: search queries (кафе, стоматология) | `Center` (coordinates, a Google Maps link with @lat,lng, from 8.0.40 also the name of a city), `RadiusKm`, `CellKm`, `MinCellKm`, `OnlyInsideArea`, `Language`, `PauseFrom`/`PauseTo`, `ShowBrowser`, `Proxy`, `ResultsLimit`, `ExportExcel`, `ExcelFolder` | Edge or Chrome |
| Подписчики Instagram | `.igf`, root `InstagramFollowersCampaign` | `Profiles`: @name, name or profile link | `Accounts`, `Proxies`, `RequestsPerHour`, `FollowersLimit`, `Unique`, `Resume`, `Contacts`, `ProfilesPerHour`, `ResultsLimit` | the user's own Instagram accounts, logged in through the browser window |
| Мониторинг цен | `.pmc`, root `PriceMonitorCampaign` | `Matrix`: cells pasted from Excel: product, our price or our product link, then competitor links | `MatrixFile`, `Headers`, `Threads`, `Retries`, `Timeout`, `Proxies`, `Rules`, `SkipOutOfStock`, `TrackChanges`, `ProductsLimit` | - |
| Участники групп Telegram | `.tgm`, root `TelegramMembersCampaign` | `Groups`: @name, name or t.me link of open groups | `Accounts`, `Proxies`, `FromMessages`, `MessagesLimit`, `Unique`, `SkipBots`, `ResultsLimit` | the user's own api_id and api_hash, login code typed by the user |
| Сообщения каналов и групп Telegram | `.tgc`, root `TelegramMessagesCampaign` | `Channels`: @name, name or t.me link | `Days`, `DateFrom`, `DateTo`, `MessagesLimit`, `OnlyNew`, `Keywords`, `ExcludeWords`, `Comments`, `DownloadMedia`, `MediaFolder`, `MaxFileMb` | as above |
| Субтитры YouTube | `.yts`, root `YouTubeSubtitlesCampaign` | `Links`: video, playlist or channel links | `Languages`, `AutoSubtitles`, `ByPhrases`, `VideosLimit`, `Pause`, `YtDlpPath`, `ExtraArguments` | the yt-dlp program |

Roots of the newer kinds: `YandexMapsCampaign` (.ymaps), `SupplierPricesCampaign` (.spc), `AiTextCampaign` (.ait), `IndexCheckCampaign` (.ixc), `ProxyCheckCampaign` (.pxc), `DataServicesCampaign` (.dataservice), `ContactFormsCampaign` (.cfc), publishing posts (.psc) and uploading to YouTube (.ytu). Their settings: `../program/choose-campaign.md`.

The Telegram kinds read a closed group or channel only when the user's account is already in it (invite link or a link to a message there). Accounts, api keys and login codes are entered by the user in the program; never ask for them in chat.

## Driving Datacol 8 directly (MCP)

Datacol 8 is also an MCP server: `Datacol8.exe mcp`. If the user works in Claude Code, Claude Desktop or Codex, offer to connect it once; then you create, change and run campaigns yourself instead of editing files.

- Claude Code (PowerShell): `claude mcp add datacol8 --scope user -- "$env:LOCALAPPDATA\Datacol8\current\Datacol8.exe" mcp`, check with `claude mcp list`.
- Claude Desktop: in `%APPDATA%\Claude\claude_desktop_config.json` a server `datacol8` with `"command": "C:\\Users\\<user>\\AppData\\Local\\Datacol8\\current\\Datacol8.exe"` and `"args": ["mcp"]`.
- Codex: in `%USERPROFILE%\.codex\config.toml` a section `[mcp_servers.datacol8]` with the same `command` and `args = ["mcp"]`.
- Another campaigns folder: add `--campaigns <folder>` after `mcp`.

Tools: `list_kinds`, `list_campaigns`, `create_campaign` (any kind; for the parser start URLs and fields with XPath at once), `get_campaign` (all settings with path, caption and value; passwords hidden), `set_input`, `set_settings` (by path; an unknown path saves nothing), `add_data_field`, `start_run` (in the background, optional result limit for a test), `run_status`, `pause_run`, `resume_run`, `stop_run`, `answer_question` (login code, captcha text), `get_results`, `get_log`.

Limits: the agent sees only the runs it started; a run started in the program window is not visible to it, and the window does not show runs the agent started. From 8.0.44 a run started by the agent goes on with the next campaign of a chain (`des/LaunchNextParser`): `run_status` of the finished run then has `next_run_id`. With `result_limit` the next campaign is not started unless `next_campaigns` is `true`, so a trial does not reach a campaign that publishes. Results also go to the campaign export (Excel and so on), logs to `Документы\Datacol_Logs`.

Runs started by the agent use the browser chosen in the campaign (`loaderSetting/BrowserEngine`). The export works as in the window: a test run writes into the user's Telegram, Google table, database or blog. Turn these off while testing (`des/ExportTelegram`, `des/ExportGoogleSheets`, `des/ExportGoogleDocs` = `NO`; `des/ExportMySQL`, `des/ExportWP` = `false`) and back on at the end, and tell the user you did it. Never start "Публикация постов" or "Публикация видео на YouTube" as a test without the user's yes: these runs publish. The same for "Данные через сервис": its runs cost the user money. The schedule cannot be set through MCP.

Setting values: lines take an array of strings (`"dns/GatherLinksAreaXPathes": ["//a[@class='next']"]`), other values as `get_campaign` shows them. `create_campaign` with `link_mode`: `all`, `IN` (same site), `OUT`, `notcollect`. A data field is changed with `set_settings` and `data_field` = its name (`TagsProcessingMode`, `CutStrings`, `FieldReplaces` and so on).

What the agent leaves to the user, because only the window has it: sign-ins (Datacol, Google, sites in "Мой Chrome"), AI keys, the Telegram bot, shared proxy sets, the schedule.

One full example, names of the arguments included (from 8.0.43 a wrong argument name is refused and nothing is done; before that it is ignored without an error):

1. `create_campaign` `{"name": "books", "kind": "parser", "input": ["https://books.toscrape.com/"], "link_mode": "IN", "link_xpaths": ["//article[@class='product_pod']//h3/a", "//li[@class='next']/a"], "fields": [{"name": "Название", "xpath": "//h1"}, {"name": "Цена", "xpath": "//div[contains(@class,'product_main')]/p[@class='price_color']"}], "add_url_field": true}`. Without `add_url_field` there is no URL column. It turns Excel on.
2. `set_settings` `{"campaign": "books", "values": {"des/ExportExcel": false, "ddgs/PageUrlToGatherDataFromMatchRules/ExistStrings": ["/catalogue/.+_\\d+/index"], "ddgs/PageUrlToGatherDataFromMatchRules/isRegex": true}}`: data only from the pages of books. One field: `{"campaign": "books", "data_field": "Цена", "values": {"FieldNecessary": true}}`.
3. `start_run` `{"campaign": "books", "result_limit": 15}`. Check that `result_limit` in the answer is 15 and not null, otherwise the run goes over the whole site: `stop_run`.
4. `run_status`, `get_results`, `get_log` with `{"run_id": "..."}`.

`get_campaign` of a parser is long (about 200 settings); from 8.0.43 add `"filter": "Proxy"` to get only the settings with this text in the path, caption or section. Captions can come in English: give the user the Russian names from this skill.

Good flow with MCP: create the campaign, `start_run` with a limit of 10-20 results, read `get_results` and `get_log`, fix XPath with `set_settings` or `add_data_field`, run again, then tell the user the campaign name to open in the program.

## The program window (names to give the user)

Campaign settings window: a search at the top (from 8.0.37), tabs "Общие" (sections Основные, Ошибки и лог, Очередь и история, Уведомления на почту, Описание), "Загрузка" (Основные, Стандартный загрузчик, Браузер, Плагин загрузки, User agent, Прокси, VPN, Замены после загрузки), "Сценарий браузера" when the browser is on, "Навигация" (Стартовые URL, Обход, Сбор ссылок, Фильтр ссылок, Дополнительно), "Сбор данных" (Страницы для сбора данных, Диапазоны сбора, Замены после сбора), "Поля данных" (the fields, below them "URL для теста" and "Тест"), "Экспорт" (Форматы, Google Документы, Excel, Свой формат, MySQL, WordPress, Веб-адрес, Плагины и следующая кампания). Areas of a page are called "диапазоны", as in Datacol 7.

Campaign tree right-click menu: "Импорт кампании...", "Экспорт кампании...", "Скопировать кампании из Datacol 7".

Datacol 8 has a Picker (choose XPath by clicking on the page) and a new campaign wizard. Browser loading uses Edge or Chrome installed on the computer (`loaderSetting/BrowserEngine`: Playwright, PuppeteerSharp, `MyChrome` = "Мой Chrome", the user's Google Chrome in a normal window with a separate Datacol profile, or `ChromeExtension` = "Мой Chrome через расширение", the user's ordinary Chrome through the Datacol extension), not the built-in CefSharp of Datacol 7. In the window both "Мой Chrome" are items of the list "Загрузчик" (from 8.0.36); in the file they are `LoaderType` = `BROWSER` plus `BrowserEngine`. Without Edge or Chrome browser campaigns do not start. `loaderSetting/PhoneView` = `true` (from 8.0.55): pages open as on an Android phone, the Picker shows the same mobile page.

## C# plugins in Datacol 8

Full guide, with loader plugins, campaign kinds and what every Datacol 7 DLL plugin becomes: `plugins-datacol8.md`. In short, the same dynamic plugins as in Datacol 7 (`plugins.md`): same namespace, class, method names and signatures, same places in the settings. Differences:
- Compiled with the latest C# (Datacol 7: C# 5). Old code compiles unchanged; new code may use modern syntax.
- `DynamicPluginData` (`ItemInfo`, `GlobalInfo`), `HtmlAgilityPack` and `LowLevel` are always available. From `LowLevel.extra` only `strip_tags`, `sc` and `GetAllLines` exist; if old code uses another `extra` function, rewrite it in plain C#.
- Plugins run on several threads at once, as in Datacol 7: keep static fields thread-safe.
- The settings window does not ask for the name of a plugin (from 8.0.50); `name` in the file only marks its lines in the log.
- A plugin that throws or returns null leaves the value unchanged and writes the error to the log; the run goes on.
- In the settings window each plugin block has "Проверить код" (compile and show errors with line numbers) and "Шаблон" (replace with a working template). Tell the user to press "Проверить код" after pasting your code.
- DLLs a plugin needs: `%APPDATA%\Datacol8\DynamicPluginLibs`, then the Datacol 7 `DynamicPluginLibs`.

## What Datacol 8 does not do

- One exception: campaigns whose loader is `D5Plugin_Chrome.dll` run without the plugin. The program turns the plugin's scenario into the scenario of the built-in browser when it opens the campaign.
- Compiled DLL plugins of Datacol 7 (imported with "Импорт плагина", chosen in the "Плагин" lists: loader, field, links, start URLs, areas, export, before export, at the end). They are skipped; a campaign whose loader is such a plugin does not start. Do not try to make them work: rebuilding them for Datacol 8 is a paid service of the Datacol team (support below). Many of them can be replaced by a dynamic C# plugin or a built-in feature: `plugins-datacol8.md` says which.
- Proxy checker campaigns of Datacol 7 (`.prch`) do not open; Datacol 8 has its own kind "Проверка прокси" (`.pxc`).
- Export by an Internet Explorer scenario (use the browser export scenario instead).

## License and demo

The license belongs to the account the user signs in with. A Datacol 7 license is found by the email it was bought with; a code bought for another email is bound in "Программа" -> "Лицензия..." -> "Покупали Datacol 7 на другую почту?" -> "Привязать код". Without a license Datacol 8 collects everything, but after the first 100 rows values longer than 7 characters are cut and end with `***` (in the window, the export and through MCP). If the user sees `***` in results, that is the demo limit, not a campaign error. License questions go to support.

Moving from Datacol 7: `migration-dc7-to-dc8.md`.

Support: support@web-data-extractor.net, https://t.me/datacol_support
