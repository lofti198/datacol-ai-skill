# Recipes

## One campaign after another (chain)

Offer it when the results of one campaign are the input of another: links -> pages, companies -> their sites, posts -> columns.

In the program: choose the first campaign, in its settings on the right turn on "Затем запустить другую кампанию", then "Какую" (the second campaign) and "Что ей передать" (a column of the first one).

- A parser gets the column as its start pages. Other kinds get it as their input.
- "Мониторинг цен" and "Данные из текста" can also take the whole table.
- Links passed as a column: a link without the site (`/product/36`) becomes a full address in versions newer than 8.0.33; in older ones collect full links.
- It is possible to pass nothing and only start the next campaign. "Цены поставщиков для JTL-Wawi" takes only that.
- The file of the second campaign keeps its own input; the passed data is used for this run only.
- The next campaign does not start if the user stopped the first one or it ended with an error.
- A chain can be longer: the second campaign has its own "Затем запустить". A campaign runs once in a chain, so a circle ends by itself.
- Test each campaign alone first, with a few lines of input, then turn the chain on.

In the file (`.dc8` and `.par`): `des/LaunchNextParser` = `true`, `des/NextParserCampaignPath` = path of the next campaign inside the campaigns folder, `des/FieldToPassAsInputToNextParser` = name of the column, `*` for the whole table, empty to pass nothing.

Through MCP: a run started with `start_run` does not start the next campaign. Run the second one yourself with `set_input` and `start_run`, or let the user start the chain in the window.

Examples:

| Task | First | Passed | Second |
|---|---|---|---|
| Emails of companies of a city | Google Maps or Yandex Maps | the column with the site | `email-parser` sample |
| Catalog in two steps | parser that collects product links | the column with the link | parser of the product page |
| Ads from Telegram as a table | Telegram messages | the column with the text | Данные из текста: "Цена: число", "Город", "Телефон" |

## Every morning by itself

"Расписание" -> "Добавить": the campaign, "По интервалу" (from seconds to days) or "По времени". The program must be running. "Для планировщика Windows..." shows how to start it from the Windows scheduler. For prices turn on "Отмечать изменения цен с прошлого запуска" (`TrackChanges`) so the changes since the last run are visible.

## Watch a site for new ads and get them in Telegram

For "tell me as soon as a new ad appears". Ready sample: `ad-parsers\olx.ua-novye` (in versions newer than 8.0.33); for another site copy it and change the start page, the links and the fields.

How it works: every run opens the list page, follows only the ads it has not seen before, takes their fields and ends in a few seconds. The schedule starts it again and again.

**Faster way, when the list already shows everything needed** (name, price, place, link): do not open the ads at all. Collect the rows from the list page itself (`ddgs/RangesMode` = `AREAS`) and set `dbs/OnlyNewRowsField` = the name of a field that is different for every row, best of all the ad number, else its URL. Each run then takes one request and gives only the rows it has not given before. Points 2-4 below are not needed in this case. In the window: "Очередь и история" -> "Только новые строки, отличать по полю". "Newer than 8.0.33" applies here too.

The interval of the schedule is not the delay of the ad: many sites put new ads into the list in batches. Measure it: run the campaign often for several minutes and compare the publication time on the page with the time of the run, before promising any speed.

What the campaign needs when it opens every ad (paths of the settings):
1. Start page = the list or the search with the newest first (`dns/StartingUrlsList`).
2. `dbs/HandleHistoryAndQueue` = `true` (remember the pages) and `dbs/StartingUrlAlways` = `true` (open the list every time). Without the second one the next run has nothing to do.
3. `dns/GatherLinksAreaXPathes`: only the ads themselves, without paid ones on top. `dns/Depth` = `1`, so the run does not walk through the other list pages.
4. The link of one ad must always look the same, or it will come again as new. If the site adds a changing tail (`?reason=...`, `#...`), cut it: `dns/linkCutStrings` = `href="([^"?]+)`, or `dns/CutAfterSharp` = `true`.
5. `WaitingTime` = `1000`, `des/RuntimeExport` = `true`, `des/ExportTelegram` = `ROWS`. Excel off: its file is written anew by every run and would hold only the last new ads. To keep everything, use the own format with `des/RewriteFile` = `false`: new lines are added to the file.

What the user does:
1. Connects the bot once: "Программа" -> "Оповещения в Telegram...".
2. "Расписание" -> "Добавить" -> "По интервалу", for example 10 seconds. The program must stay open. The MCP tools cannot make a schedule, the user does it in the window.

The first run sends what is already on the page (20 messages and a file with the rest). A site may refuse such frequent requests: then a minute or more between the runs. When the interval is under 10 minutes, the program does not send a notice about every start and end, and tells about a problem once an hour.

Test through MCP or by hand: run it twice in a row. The second run must give only what was added in between, usually 0 rows.

## Results and notices in Telegram

Versions newer than 8.0.33. One bot of the user for the whole program: "Программа" -> "Оповещения в Telegram...", the token from @BotFather, then "Подключить" and Start in Telegram. The user types the token in the program; never ask for it in chat.

- **Notices:** the end of a run, problems, starts by schedule; each has its own checkbox in that window.
- **Results:** in the campaign settings "Экспорт" -> "Форматы" -> "Telegram": "Файлом Excel" or "Строками в сообщениях" (`des/ExportTelegram` = `NO`, `FILE`, `ROWS`). With rows, the first 20 of a run come as messages and the rest as one file. Other campaign kinds have the same setting next to "Выгружать в Excel" (`ExportTelegram`).
- Notices by e-mail are set in each parser: "Общие" -> "Уведомления на почту".

## The site does not open: 403, 429, a robot check

Go through this in order, one change at a time:
1. Look at the log and at the page the browser shows. A block is not an XPath problem.
2. Fewer threads and longer pauses.
3. The parser loads without a browser: turn the browser on.
4. Browser "Мой Chrome": the user's Google Chrome in a normal window with a separate Datacol profile. Sign-ins stay, robot checks pass better, and the user can answer a check in the window. "Открыть мой Chrome" lets them sign in before the run. Proxies and User-Agent of the campaign do not apply there.
   There is also "Мой Chrome через расширение" (`loaderSetting/BrowserEngine` = `ChromeExtension`, from 8.0.33): pages open in the user's ordinary Chrome with the sign-ins they already have. It needs the Datacol extension once: the button "Подключить расширение" shows the steps. During the run Chrome shows a bar about debugging, "Отмена" on it stops the run. Chrome 125 or newer. Proxies and User-Agent do not apply there either.
5. Proxies: check them with "Проверка прокси" on that very site, save the working ones as a set, choose the set in the campaign.
6. VPN: "Все настройки" -> "Загрузка" -> "VPN": NordVPN, Mullvad, Windows VPN connections or own command; countries, one per line; change after so many pages or when the site refuses. It changes the address of the whole computer, and only one such campaign runs at a time. Settings: `loaderSetting/VpnProgram`, `VpnPlaces`, `VpnEveryPages`, `VpnOnBlock`.

Datacol does not solve captchas by itself.

## Endless scroll and "show more"

For a parser with the browser there is a checkbox right in the main settings, "Подгружать список прокруткой": Datacol scrolls the list or presses the "show more" button, waits for new items and collects them as it goes. In the browser scenario it is the step "Прокрутка с подгрузкой" (`LoadMoreActionSetting`): `ItemXpath` (one item of the list), `Xpath` (the button, empty = scroll), `Timeout`, `MaxLoads`. Old scenarios with a scroll and a counter keep working.

## Characteristics of a product, each in its own column

One field with an XPath of the whole characteristics block (a table or a list), then in the field settings "Теги" -> "Характеристики: название и значение" (`TagsProcessingMode` = `SPECS`). In Excel every characteristic gets its own column. For this "Экспортировать по ходу работы" must be off. Databases and own formats get them as one column.

## Compare my prices with competitors

1. "Мониторинг цен", paste a table from Excel: product, our price, links of competitors.
2. The price is found automatically on most shops. If it is wrong for a site, add a rule in "Правила цены для сайтов": `part of the address | XPath`.
3. "Прайсы поставщиков": the user's supplier files give the purchase price; then the program can suggest a new price that is lower than competitors but not below the minimum markup.

## Numbers and long texts in Excel

An Excel cell holds 32 767 characters. For long articles use the "Свой формат" export (CSV or text) as well.

## Move a campaign to another computer

Right click -> "Экспорт кампании...", then "Импорт кампании..." there (or drag the file onto the tree). A parser can also be exported as `.par` for Datacol 7; the other kinds exist only in Datacol 8.
