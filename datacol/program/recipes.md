# Recipes

## One campaign after another (chain)

Offer it when the results of one campaign are the input of another: links -> pages, companies -> their sites, posts -> columns.

In the program: choose the first campaign, in its settings on the right turn on "Затем запустить другую кампанию", then "Какую" (the second campaign) and "Что ей передать" (a column of the first one).

- A parser gets the column as its start pages. Other kinds get it as their input.
- "Мониторинг цен" and "Данные из текста" can also take the whole table.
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

"Расписание" -> "Добавить": the campaign, "По интервалу" or "По времени". The program must be running. "Для планировщика Windows..." shows how to start it from the Windows scheduler. For prices turn on "Отмечать изменения цен с прошлого запуска" (`TrackChanges`) so the changes since the last run are visible.

## The site does not open: 403, 429, a robot check

Go through this in order, one change at a time:
1. Look at the log and at the page the browser shows. A block is not an XPath problem.
2. Fewer threads and longer pauses.
3. The parser loads without a browser: turn the browser on.
4. Browser "Мой Chrome": the user's Google Chrome in a normal window with a separate Datacol profile. Sign-ins stay, robot checks pass better, and the user can answer a check in the window. "Открыть мой Chrome" lets them sign in before the run. Proxies and User-Agent of the campaign do not apply there.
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
