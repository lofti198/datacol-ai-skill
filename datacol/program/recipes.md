# Recipes

## One campaign after another (chain)

Offer it when the results of one campaign are the input of another: links -> pages, companies -> their sites, posts -> columns.

In the program: choose the first campaign, in its settings on the right turn on "Затем запустить другую кампанию", then "Какую" (the second campaign) and "Что ей передать" (a column of the first one).

- A parser gets the column as its start pages. Other kinds get it as their input.
- From 8.0.57 the column "Сайт", if there is one, is offered by itself. In older versions choose it by hand after maps: there is also a column with the link to the map.
- "Мониторинг цен" and "Данные из текста" can also take the whole table.
- Links passed as a column: a link without the site (`/product/36`) becomes a full address.
- Chain on another computer: put all its files into the campaigns folder; from 8.0.37 the next campaign is found by its name even if the subfolders differ.
- It is possible to pass nothing and only start the next campaign. "Сравнение прайсов поставщиков" took only that before 8.0.68; now it also takes a whole table as one more price list.
- The file of the second campaign keeps its own input; the passed data is used for this run only.
- The next campaign does not start if the user stopped the first one or it ended with an error.
- A chain can be longer: the second campaign has its own "Затем запустить". A campaign runs once in a chain, so a circle ends by itself.
- Test each campaign alone first, with a few lines of input, then turn the chain on.

In the file (`.dc8` and `.par`): `des/LaunchNextParser` = `true`, `des/NextParserCampaignPath` = path of the next campaign inside the campaigns folder, `des/FieldToPassAsInputToNextParser` = name of the column, `*` for the whole table, empty to pass nothing.

Through MCP (from 8.0.44): `start_run` goes on with the next campaign, its run is `next_run_id` in `run_status`. A trial with `result_limit` stops after the first campaign unless you pass `next_campaigns`: `true`. The three chain settings are in `get_campaign` and `set_settings` of every kind. Before 8.0.44 run the second campaign yourself with `set_input` and `start_run`.

Examples:

| Task | First | Passed | Second |
|---|---|---|---|
| Emails of companies of a city | Google Maps or Yandex Maps | the column with the site | `email-parser` sample |
| Messages to companies of a city | Google Maps or Yandex Maps | the whole table, so that the message can use `%Название%` | Сообщения через формы сайтов (from 8.0.54) |
| Catalog in two steps | parser that collects product links | the column with the link | parser of the product page |
| Ads from Telegram as a table | Telegram messages | the column with the text | Данные из текста: "Цена: число", "Город", "Телефон" |
| Collected news into my channel or blog | parser or Telegram messages | the whole table | Данные из текста ("Текст: перескажи своими словами") -> the whole table -> Публикация постов |

## Every morning by itself

"Расписание" -> "Добавить": the campaign, "По интервалу" (from seconds to days) or "По времени" (hours `6,18`, minutes `0`). The program must be open, "Сворачивать в трей" keeps it out of the way. "Для планировщика Windows..." shows how to start it from the Windows scheduler. For prices turn on "Отмечать изменения цен с прошлого запуска" (`TrackChanges`) so the changes since the last run are visible.

## Watch a site for new ads and get them in Telegram

For "tell me as soon as a new ad appears". Ready samples: `ad-parsers\kleinanzeigen.de-novye` (reads only the list) and `ad-parsers\olx.ua-novye` (opens every ad); for another site copy it and change the start page, the links and the fields.

How it works: every run opens the list page, follows only the ads it has not seen before, takes their fields and ends in a few seconds. The schedule starts it again and again.

**Faster way, when the list already shows everything needed** (name, price, place, link): do not open the ads at all. Collect the rows from the list page itself (`ddgs/RangesMode` = `AREAS`) and set `dbs/OnlyNewRowsField` = the name of a field that is different for every row, best of all the ad number, else its URL. Each run then takes one request and gives only the rows it has not given before. Points 2-4 below are not needed in this case. In the window: "Очередь и история" -> "Только новые строки, отличать по полю". `dbs/OnlyNewRowsBreak` (from 8.0.35) = minutes: after a longer break the run only remembers what is there and does not send a pile of old rows. `dbs/UniqueRowsField` is a different setting: it removes repeats inside one run.

The interval of the schedule is not the delay of the ad: many sites put new ads into the list in batches. Measure it: run the campaign often for several minutes and compare the publication time on the page with the time of the run, before promising any speed.

**Once a day into a Google table instead of Telegram:** the same campaign, `des/ExportGoogleSheets` = `APPEND` (the user signs in to Google once, see below), `des/ExportTelegram` = `NO`, and in "Расписание" "По времени", hours `7`, minutes `0`. Every morning only the new rows are added at the end.

What the campaign needs when it opens every ad (paths of the settings):
1. Start page = the list or the search with the newest first (`dns/StartingUrlsList`).
2. `dbs/HandleHistoryAndQueue` = `true` (remember the pages) and `dbs/StartingUrlAlways` = `true` (open the list every time). Without the second one the next run has nothing to do.
3. `dns/GatherLinksAreaXPathes`: only the ads themselves, without paid ones on top. `dns/Depth` = `1`, so the run does not walk through the other list pages.
4. The link of one ad must always look the same, or it will come again as new. If the site adds a changing tail (`?reason=...`, `#...`), cut it: `dns/linkCutStrings` = `href="([^"?]+)`, or `dns/CutAfterSharp` = `true`.
5. `des/RuntimeExport` = `true`, `des/ExportTelegram` = `ROWS`. Excel off: its file is written anew by every run and would hold only the last new ads. To keep everything, use the own format with `des/RewriteFile` = `false`: new lines are added to the file.

What the user does:
1. Connects the bot once: "Программа" -> "Настройки программы..." -> "Оповещения в Telegram".
2. "Расписание" -> "Добавить" -> "По интервалу", for example 10 seconds. The program must stay open. The MCP tools cannot make a schedule, the user does it in the window.

The first run sends what is already on the page (20 messages and a file with the rest). A site may refuse such frequent requests: then a minute or more between the runs. When the interval is under 10 minutes, the program does not send a notice about every start and end, and tells about a problem once an hour.

Test through MCP or by hand: run it twice in a row. The second run must give only what was added in between, usually 0 rows.

## Results and notices in Telegram

One bot of the user for the whole program: "Программа" -> "Настройки программы..." -> "Оповещения в Telegram", the token from @BotFather, then "Подключить" and Start in Telegram. The user types the token in the program; never ask for it in chat.

- **Notices:** the end of a run, problems, starts by schedule; each has its own checkbox in that window.
- **Results:** in the campaign settings "Экспорт" -> "Форматы" -> "Telegram": "Файлом Excel" or "Строками в сообщениях" (`des/ExportTelegram` = `NO`, `FILE`, `ROWS`). With rows, the first 20 of a run come as messages and the rest as one file. Other campaign kinds have the same setting next to "Выгружать в Excel" (`ExportTelegram`). "Подключить группу" in the bot window sends everything to a group, so the whole team sees it.
- Notices by e-mail are set in each parser: "Общие" -> "Уведомления на почту".

## Results in Google Sheets and Google Docs

From 8.0.40, for every campaign kind.

1. The user signs in once: "Программа" -> "Настройки программы..." -> "Google Таблицы" -> "Войти в Google", and ticks the access to files. Datacol sees only the files it works with itself. The agent cannot do this step.
2. "Экспорт" -> "Google Таблицы": "Добавлять строки в конец" or "Заменять все строки" (`des/ExportGoogleSheets` = `APPEND` or `REPLACE`; in other kinds `ExportGoogleSheets`). The program makes the table itself at the first run and then writes into the same one; the link is in the log.
3. "Google Документы" for articles (`des/ExportGoogleDocs`): `ROWS` = a document per row in a folder with the name of the campaign, `ONE` = one document per run. Template (`des/GoogleDocsTemplate`): `<h1>%Название%</h1>%Описание%`.

The user may move columns and add their own: rows go under their names. Nothing appeared: the reason is in the log, most often the sign-in or the missing tick for files. Excel is saved in any case.

## Results to a web address: CRM, n8n, Make, own site

From 8.0.54, for every campaign kind. "Экспорт" -> "Форматы" -> "Отправить на веб-адрес (API)", below it the section "Веб-адрес".

| Setting | Meaning |
|---|---|
| `des/ExportWebAddress` = `true` | on |
| `des/WebAddressUrl` | the address that takes the data, whole, with `https://`: a webhook of n8n or Make, a script of the site |
| `des/WebAddressHeader` | only if the address asks for a key: `Authorization: Bearer key` |
| `des/WebAddressFinish` = `true` | parser only: one more request after all rows, how the run ended. Leave it off if the receiver expects only rows |

- POST with JSON, up to 200 rows in a request: `event` (`rows`), `id`, `run_id`, `seq`, `campaign`, `count`, `rows` (objects: column name -> value). `id` is also in the header `Idempotency-Key`: a repeat has the same one, so the receiver can drop it.
- The last request (`event` = `finish`): `outcome` (`finished`, `stopped`, `too_many_errors`, `failed`, `interrupted`), `limit_reached`, `batches`, `rows`, `pages_ok`, `pages_failed`.
- Any answer 2xx means "taken". No answer, 408, 425, 429 or 5xx: three tries at the end of the run, then the rows wait on the computer up to 14 days and go at the next run of the campaign.
- A redirect to another site is not followed: give the final address. Google Apps Script works.
- The address and the key are secrets: the user types them in the program, do not ask for them in chat. The log shows only the name of the site.
- Help in Russian: https://www.web-data-extractor.net/help/otpravka-na-veb-adres

## Publish what was collected

Kind "Публикация постов" (from 8.0.35, WordPress from 8.0.41). It takes a table with "Текст" and "Картинка" or the results of the previous campaign.

- **Telegram:** the bot of the program ("Программа" -> "Настройки программы..." -> "Оповещения в Telegram") must be an administrator of the channel; `TelegramChannel` = `@name`.
- **WordPress:** the user makes an application password in the blog ("Пользователи" -> "Профиль" -> "Пароли приложений") and types it in the settings tab "WordPress". Title, text, categories and tags can use columns: `%Название%`. Pictures go into the media library. "Черновик" is on at first.
- **Facebook, Instagram:** through Chrome where the user is signed in. The sites do not allow automatic actions and may restrict the account.
- **No picture of its own** (from 8.0.43): "Подобрать картинку по словам" (`PictureWords`), for example `%Название%` or just `кофе`. One photo per post from the free photo bank Pexels, its author is named in the post. It needs the user's own free Pexels key: "Программа" -> "Настройки программы..." -> "Ключи AI", row "Pexels, фото к постам". Empty = no search. Nothing found: the post goes out without a picture (not to Instagram, which needs one). It does not download pictures in bulk: the rules of Pexels forbid it.
- `MaxPosts` per run, the rest goes out in the next runs, nothing twice. With the schedule this gives several posts a day.
- "Показать мне перед публикацией" asks about each post. Unattended publishing by schedule needs it off: only the user decides that, after a few posts they have seen.

The older way from any campaign, "Экспорт" -> "WordPress", works through XML-RPC, which some blogs switch off.

## Pictures described by AI

From 8.0.42, kind "Данные из текста". A table with a column of pictures (an address or a path to a file; jpg, png, webp, gif up to 7 MB), "Первая строка - заголовки" on, `Pictures` = `true`; the column is found by itself or set in `PictureColumn`. Fields: "Описание: что на картинке, одним предложением", "Теги: через запятую". The model must be able to read pictures. A picture that did not load is named in the column "Примечание", the other rows go on.

## Articles from many different sites

One field, type "Специальное значение" -> "Текст статьи" (`FieldType` = `spec`, `SpecValueType` = `ARTICLE`, from 8.0.40): the program finds the main text of any page without XPath. Sample: `content-parsers\articles-parser`.

## The site does not open: 403, 429, a robot check

Go through this in order, one change at a time:
1. Look at the log and at the page the browser shows. A block is not an XPath problem.
2. 1-2 threads and a pause of 3 to 8 seconds: "Пауза между загрузками, секунд" (`dbs/Interval` = `3`, `dbs/IntervalTo` = `8`). `WaitingTime` is not a pause.
3. The parser loads without a browser: turn the browser on.
4. Browser "Мой Chrome": the user's Google Chrome in a normal window with a separate Datacol profile. Sign-ins stay, robot checks pass better, and the user can answer a check in the window. "Открыть мой Chrome" lets them sign in before the run. Proxies and User-Agent of the campaign do not apply there. From 8.0.36 both kinds of "Мой Chrome" are chosen right in the list "Загрузчик".
   There is also "Мой Chrome через расширение" (`loaderSetting/BrowserEngine` = `ChromeExtension`): pages open in the user's ordinary Chrome with the sign-ins they already have. It needs the Datacol extension once: the button "Подключить расширение" shows the steps, the extension itself is already on the computer. During the run Chrome shows a bar about debugging, "Отмена" on it stops the run. Chrome 125 or newer. Proxies and User-Agent do not apply there either.
5. Proxies: check them with "Проверка прокси" on that very site, save the working ones as a set, choose the set in the campaign.
6. VPN: "Все настройки" -> "Загрузка" -> "VPN": NordVPN, Mullvad, Windows VPN connections or own command; countries, one per line; change after so many pages or when the site refuses. It changes the address of the whole computer, and only one such campaign runs at a time. Settings: `loaderSetting/VpnProgram`, `VpnPlaces`, `VpnEveryPages`, `VpnOnBlock`.

So that blocked pages are not lost: "Возвращать страницы с ошибкой в очередь" (`dbs/ReputPagesToQueue` = `true`, `dbs/MaxQueueReputs` = `3`), and a text of the block page in `dbs/InvalidRegexes`.

Datacol does not solve robot checks by itself. A step "Действие пользователя" in the browser scenario stops the run and tells the user what to do in the window. Some sites close themselves from any automatic collection: say so. For some of them a paid data service has the data: kind "Данные через сервис" (from 8.0.51), list of sites in `choose-campaign.md`.

## Endless scroll and "show more"

For a parser with the browser there is a checkbox right in the main settings, "Подгружать список прокруткой": Datacol scrolls the list or presses the "show more" button, waits for new items and collects them as it goes. In the browser scenario it is the step "Прокрутка с подгрузкой" (`LoadMoreActionSetting`): `ItemXpath` (one item of the list), `Xpath` (the button, empty = scroll), `Timeout`, `MaxLoads`. Old scenarios with a scroll and a counter keep working.

## Characteristics of a product, each in its own column

One field with an XPath of the whole characteristics block (a table or a list), then in the field settings "Теги" -> "Характеристики: название и значение" (`TagsProcessingMode` = `SPECS`). In Excel every characteristic gets its own column. Before 8.0.41 "Экспортировать по ходу работы" must be off for this; from 8.0.41 Excel is written at the end of the run anyway. Databases and own formats get them as one column. One characteristic of them (from 8.0.44): `%field name: characteristic%`, for example `%Характеристики: Цвет%`, in the own format, SQL, WordPress, a browser scenario and (from 8.0.45) Google Docs; empty if the product does not have it.

## A file that Prom.ua or Shopify imports

From 8.0.60, only for the site parser. "Экспорт" -> "Файл для магазина" (`des/ExportShop` = `PROM` or `SHOPIFY`, `NO` = off). Next to the Excel file appears "<name> - Prom.ua.xlsx" (sheets for products and groups) or "<name> - Shopify.csv" (several files above 14 MB; products come as drafts). The user imports it in the shop.

Columns are found by the names of the fields: Название, Цена, Описание (tags `SAVE`), Фото, Наличие, Остаток, Артикул or Код товара, Бренд, Категория, Штрихкод, URL. Photos must be links: `DownloadFiles` = `false`. Characteristics: one field with `TagsProcessingMode` = `SPECS`. Another name: `des/ShopColumns`, one per line, `column of the shop = field`; a value for all products in quotes, `Status = "active"`. Sample: shop-parsers/rozetka.com.ua-dlya-prom.ua.

## Articles and posts from sources (YouTube -> articles -> blog)

From 8.0.63, campaign kind `ai-write` (file `.aiw`, needs an AI key set by the user in the program). `Sources` or `SourcesFile`; `Mode` = `each` (a text per source), `all` (one text of all), `plan` (a text per line of `Topics`, all sources are sent for every topic). `Fields`: what to write, one per line, `Name: what it should be like`; every line is a result column. `Task`: tone and audience. `OwnFacts` = `true` lets the model add facts, listed in the column "Проверить факты". `TextsLimit` = `1` for a try: the service charges for every text.

Chain: `youtube-subtitles` -> `ai-write` -> `social-posts`, each passes the whole table (`des/FieldToPassAsInputToNextParser` = `*`). The posting campaign finds "Заголовок" and "Пост" by name; for WordPress set `WordPressText` = `%Статья%`. From 8.0.68 a column "Пост для Telegram", "Пост для Facebook" or "Пост для Instagram" (add it to `Fields`) is the text for that network, the others get the usual post. WordPress posts are drafts by default, posts in Telegram, Facebook and Instagram go out at once: run the writing campaign alone first and let the user read the texts.

## Compare my prices with competitors

1. "Мониторинг цен", paste a table from Excel: product, our price, links of competitors.
2. The price is found automatically on most shops. If it is wrong for a site, add a rule in "Правила цены для сайтов": `part of the address | XPath`.
3. "Прайсы поставщиков": the user's supplier files give the purchase price; then the program can suggest a new price that is lower than competitors but not below the minimum markup.

## Numbers and long texts in Excel

Postal codes, phones and long codes keep their zeros, "+" and digits (from 8.0.37). Dates with dots are always day.month.year on any Windows, "09/2008" stays text, whole numbers of 12 to 15 digits are shown in full and not as 1.6E+11 (from 8.0.48). More than a million rows go to several sheets (from 8.0.40). An Excel cell holds 32 767 characters. For long articles use the "Свой формат" export (CSV or text) as well.

## Move a campaign to another computer

Right click -> "Экспорт кампании...", then "Импорт кампании..." there (or drag the file onto the tree). From 8.0.46: the arrow down above the list of campaigns -> "По ссылке..." takes a campaign from a web address, a `.zip` archive is imported as it is, and a file can be dropped anywhere on the window. From 8.0.59 a Content Downloader project (`.cdp`) is imported the same way: links, field names and the borders used in its output template are carried over, borders and template macros that could not be are listed in the campaign description; cookies, proxies and the site scanner have to be set again. If a campaign with this name exists, the new one gets a number, the old one is not touched. A parser can also be exported as `.par` for Datacol 7; the other kinds exist only in Datacol 8.
