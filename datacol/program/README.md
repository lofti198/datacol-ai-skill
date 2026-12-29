# Datacol 8: what the program can do and how to advise the user

Read this folder when the user asks "can Datacol do X", "what should I run for X", "how do I run one campaign after another", or when their task is bigger than one parser. State of the program: version 8.0.57, 28 December 2026. "From 8.0.40" means the feature appeared in that version. If the user does not see something described here, first ask for their version and suggest the update.

- `choose-campaign.md`: which campaign to take for which task, all campaign kinds with their input and settings.
- `recipes.md`: ready ways to solve common tasks: chains of campaigns, schedule, watching a site for new ads, results in Google Sheets, Telegram and WordPress, collect - rewrite - publish, blocked sites, endless scroll, characteristics in columns, supplier prices.
- `faq.md`: short checked answers to what users ask most: license, two computers, missing rows, where the file is.
- `mac-and-server.md`: the test versions for Mac, for Linux with windows and for a server without a window.

## The idea in five lines

1. One job is one **campaign**. The campaign tree is on the left, the chosen campaign's input (start pages, search queries, a product table) is in the middle, its main settings are on the right, "Все настройки" opens the rest.
2. "Запустить" (F5) starts it. The run appears in the table below, its results and log open in a window of their own (from 8.0.40); a double click on the run shows it again, closing it does not stop the campaign. Several campaigns can run at the same time. From 8.0.58, with more than one run in the table, "Остановить все" and "Убрать завершенные" are above it; a coloured dot shows the state.
3. A **site parser** takes data from any site by the user's fields. The **other kinds** do one job each without fields and XPath: maps, Telegram, Instagram, price monitoring, publishing posts and so on.
4. Results go to Excel by default ("Папка результатов" shows the file). Every kind can also write Google Sheets and Google Docs, CSV or any text format with upload to FTP, MySQL or MS SQL, WordPress, a web address (from 8.0.54), and send results to Telegram (all kinds: from 8.0.40; before that some of these only in the parser).
5. A campaign can start another one when it ends and hand its results over (a chain), and it can start by itself on a schedule.

## How to advise

1. Find out the goal, not only the site: what the user needs in the end (a table of phones, new prices every morning, posts turned into columns).
2. Look for a campaign kind that does it (`choose-campaign.md`) before you offer a parser with XPath. Then look for a ready sample in the campaign tree. Build a new parser only if neither fits.
3. If the task has two steps, offer a chain and name both campaigns and the column passed between them.
4. Give the click path with the names as they are in the window. The window can be in Russian, English or German: name buttons in the user's language if you see it, and give the Russian name otherwise.
5. If the MCP tools are connected, set the campaign up yourself instead of explaining: create it, try it with 10-20 results, show the rows, then say what is left for the user (sign-ins, keys, schedule).
6. Suggest a trial first: a small limit of results, look at the table, then the full run.
7. Say plainly what does not work: a site that refuses access will not open because of a better XPath; a captcha is answered by the user. Never promise something that is not described in this skill.

## Main places of the window

| Place | What for |
|---|---|
| "Новая кампания" (Ctrl+N) | Choose the kind; for a parser a wizard helps to pick the fields on the page |
| Settings under the input | The main settings; for a parser also the browser, scrolling and "Затем запустить другую кампанию" |
| "Все настройки" (Ctrl+D) | Everything else, with a search at the top. The "?" sign next to a setting opens a short hint; in the Russian window its link "Подробнее" leads to the right place of the help (parser: from 8.0.50, other kinds: from 8.0.53). The arrow next to the button leads straight to a section (from 8.0.41) |
| Window of the results | Rows, log, "Открыть файл" (from 8.0.42), right click on a cell: copy, open the link. Several reports of one campaign are on tabs (from 8.0.42). At the bottom the current step, "Подробно" shows every step in the log (from 8.0.54) |
| "Папка результатов" | Shows the result file of the chosen run |
| "Расписание" | Runs by time or interval, also every few seconds |
| "Программа" | Language, theme, tray, "Предлагать обновления", "Лицензия...", and "Настройки программы...": a window with the sections "Новые кампании", "Ключи AI" (from 8.0.51 also the keys of TMAPI and Apify), "Оповещения в Telegram", "Google Таблицы", "Наборы прокси", "Наборы User-Agent", "Обновления и поддержка". Before 8.0.60 these were items of the menu itself ("Программа" -> "Ключи AI..." and so on) |
| Settings of a campaign | From 8.0.60 the settings of several campaigns can be open at once, to copy from one to another. While they are open, the campaign is changed only there; do not edit its file then. From 8.0.61 data fields move whole: Ctrl+C in the list of fields of one campaign, Ctrl+V in the list of the other; the right click there also has "Копировать все поля" |
| Arrow down above the campaign tree | Import a campaign from a file, a `.zip` or a link (from 8.0.46) |
| Right click on the campaign tree | Copy, import, export, copy campaigns from Datacol 7 |
