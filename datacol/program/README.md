# Datacol 8: what the program can do and how to advise the user

Read this folder when the user asks "can Datacol do X", "what should I run for X", "how do I run one campaign after another", or when their task is bigger than one parser. State of the program: version 8.0.33 and what comes right after it, 24 December 2026. What is newer than 8.0.33 is marked so. If the user does not see something described here, first ask for their version and suggest the update.

- `choose-campaign.md`: which campaign to take for which task, all campaign kinds with their input and settings.
- `recipes.md`: ready ways to solve common tasks: chains of campaigns, schedule, watching a site for new ads, results in Telegram, blocked sites, endless scroll, characteristics in columns, supplier prices.

## The idea in five lines

1. One job is one **campaign**. The campaign tree is on the left, the chosen campaign's input (start pages, search queries, a product table) is in the middle, its main settings are on the right, "Все настройки" opens the rest.
2. "Запустить" (F5) starts it. The run appears in the table below; the results and the log open under it. Several campaigns can run at the same time.
3. A **site parser** takes data from any site by the user's fields. The **other kinds** do one job each without fields and XPath: maps, Telegram, Instagram, price monitoring and so on.
4. Results go to Excel by default ("Папка результатов" shows the file); the parser can also write CSV or any text format, databases and WordPress, and every kind can send its results to Telegram (newer than 8.0.33).
5. A campaign can start another one when it ends and hand its results over (a chain), and it can start by itself on a schedule.

## How to advise

1. Find out the goal, not only the site: what the user needs in the end (a table of phones, new prices every morning, posts turned into columns).
2. Look for a campaign kind that does it (`choose-campaign.md`) before you offer a parser with XPath. Then look for a ready sample in the campaign tree. Build a new parser only if neither fits.
3. If the task has two steps, offer a chain and name both campaigns and the column passed between them.
4. Give the click path with the names as they are in the window. The window can be in Russian, English or German: name buttons in the user's language if you see it, and give the Russian name otherwise.
5. Suggest a trial first: a small limit of results, look at the table, then the full run.
6. Say plainly what does not work: a site that refuses access will not open because of a better XPath; a captcha is answered by the user. Never promise something that is not described in this skill.

## Main places of the window

| Place | What for |
|---|---|
| "Новая кампания" (Ctrl+N) | Choose the kind; for a parser a wizard helps to pick the fields on the page |
| Settings under the input | The main settings; for a parser also the browser, scrolling and "Затем запустить другую кампанию" |
| "Все настройки" (Ctrl+D) | Everything else |
| "Папка результатов" | Shows the result file of the chosen run |
| "Расписание" | Runs by time or interval, also every few seconds |
| "Программа" | Language, theme, "Ключи AI...", "Наборы прокси...", "Наборы User-Agent...", "Настройки новых кампаний...", "Оповещения в Telegram..." (newer than 8.0.33), "Скриншот для поддержки" |
| Right click on the campaign tree | Copy, import, export, copy campaigns from Datacol 7 |
