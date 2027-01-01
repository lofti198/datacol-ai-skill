# Questions users ask, with checked answers

State: version 8.0.71, 1 January 2027. Answer in the user's language, in one or two plain sentences, then the click path. The version number is at the bottom of the program window.

## License and sign-in

| Question | Answer |
|---|---|
| Do I need a code for Datacol 8? | No. The license belongs to the account: sign in with the email it was bought for. |
| I signed in, but there is no license | Datacol 7 was probably bought for another email. "Программа" -> "Лицензия...", click "Покупали Datacol 7 на другую почту?", enter the activation code from the purchase email, "Привязать код". If it does not help, write to support. |
| Can I work on two computers? | The license is not tied to a computer: sign in on the other one. Only one running copy works at a time, so the first computer will ask to sign in again. Campaigns do not move by themselves, see "Move a campaign to another computer" in `recipes.md`. |
| What is "the first 100 rows"? | Without a license the program collects everything, but after 100 result rows values longer than 7 characters are cut and end with `***`. A row is usually one product or one ad. |
| Values end with `***` | The demo limit, not an error of the campaign. |
| Windows warns about the installer | It has no digital signature yet: "Подробнее" -> "Выполнить в любом случае". |
| How do I update? | The program offers it. By hand: "Программа" -> "Настройки программы..." -> "Обновления и поддержка" -> "Проверить обновления". From 8.0.65 the answer is shown under the button, then "Установить обновление". Campaigns and settings stay. |

## Results

| Question | Answer |
|---|---|
| Where is my file? | "Папка результатов" at the top of the window. By default Excel files are in "Документы", with the name of the campaign. |
| Fewer rows than on the site | Look in this order: a limit ("Результатов за запуск", "Страниц за запуск"); "Обязательное поле" on a field that is sometimes empty; a list that loads by scrolling while "Подгружать список прокруткой" is off; the next pages are not among the links; errors 403, 429 and timeouts in the log; pages already in the history. |
| Some pages did not load, must I run everything again? | No, from 8.0.64: when a run of a site parser has ended, the button "Повторить ошибки (N)" above the log collects only those pages. The rows stay in the window, the first Excel file is not changed, the repeat goes to a file with a number, for example "товары (2).xlsx". The button works while the program is open. For a page that is not on the site (404) a repeat does not help. |
| The window shows only some rows | It shows the last rows, the file has all of them. The number: "Результатов в окне программы". |
| Yesterday's file was replaced | Turn on "Добавлять дату и время к имени" ("Экспорт" -> "Excel"). |
| Postal codes or phones lost zeros or "+" | Fixed in 8.0.37: update the program. |
| The program broke off while saving Excel, is the old file lost? | From 8.0.53 no: the new file is written next to the old one and takes its place only when it is complete. |
| Can it write to Google Sheets? | Yes, from 8.0.40, see `recipes.md`. |
| What is the program doing now, is it stuck? | From 8.0.54 the bottom of the results window shows the current step and how many seconds it takes. The checkbox "Подробно" at the log writes every step there (all campaign kinds: from 8.0.56). These steps do not go to the log file. |
| Can it write articles or posts for me? | Yes, from 8.0.63: campaign "Тексты нейросетью" writes them from the user's sources (video subtitles, posts, articles) with the user's own AI key. The service charges for every text: for a try set "Написать первых текстов" to 1. See `recipes.md`. |
| Can it send results to my site, CRM, n8n or Make? | Yes, from 8.0.54: "Экспорт" -> "Отправить на веб-адрес (API)", see `recipes.md`. |
| There is no log file | "Все настройки" -> "Общие" -> "Ошибки и лог" -> "Писать лог в файл". Files are in `Документы\Datacol_Logs`; the button "Файл лога" in the results window opens the folder. |

## Setting up

| Question | Answer |
|---|---|
| Can I set defaults for all new campaigns? | "Программа" -> "Настройки программы..." -> "Новые кампании": folder for Excel, pauses, repeats and so on. Existing campaigns do not change. From 8.0.66 they can be taken from a ready campaign of the site parser: right click -> "Использовать настройки для новых кампаний..." (loader, pauses, threads, repeats, proxies, e-mail notices, Excel folder; not start URLs, links, fields, scenarios). |
| How do I move a campaign or a folder to another folder? | From 8.0.66 right click -> "Перенести...", choose the folder. Or drag it with the mouse; from 8.0.67 the program asks before it moves a dragged folder. |
| The price stands in two different places | One field, two XPaths: in the Picker "Добавить XPath" or Ctrl+click. The first one that finds a value is used, so the discount price goes first. If the second place is only on another page: open that page in the Picker, then "Добавить XPath" and click (from 8.0.57; before that press "Добавить XPath" first and open the other page after it). |
| The mobile version of the site is simpler | From 8.0.55 "Открывать страницы как на телефоне" ("Все настройки" -> "Загрузка" -> "Браузер", also in the wizard). Turn it on before choosing the fields: the mobile version has other XPaths. It needs the browser. |
| What pause should I set? | It depends on the site. If it refuses: 1-2 threads and "Пауза между загрузками" from 3 to 8 seconds. |
| Move replaces from one field to another | In the replaces of the field there are "Импорт из файла..." and "Экспорт в файл..."; the whole field is copied with "Копировать" next to the list of fields (from 8.0.38). |
| I cannot find a setting | The search at the top of the settings window (from 8.0.37). The arrow next to "Все настройки" leads straight to a section (from 8.0.41). |
| What does a setting mean? | The "?" sign next to its name (from 8.0.50): a short hint, "Подробнее" opens the help. The help is in Russian, so the English and German windows show the hint without the link. |
| A ready campaign stopped collecting | "Программа" -> "Настройки программы..." -> "Обновления и поддержка" -> "Проверить обновления": from 8.0.52 repaired ready campaigns come from the server without a new version. The user's start pages and export stay. A campaign with changed fields is not updated: take a fresh copy of the ready one. |
| Where do I get the Chrome extension? | It is already on the computer with the program, nothing to download: choose the browser "Мой Chrome через расширение", "Подключить расширение", and follow the steps of the window. From 8.0.53 it shows the path to the folder. Steps with pictures: https://www.web-data-extractor.net/datacol-8/rasshirenie-chrome |
| I was sent a campaign, how do I open it? | Drop the file or the `.zip` archive anywhere on the window. If it is a link: the arrow down above the list of campaigns -> "По ссылке..." (from 8.0.46). |
| "Мой Chrome через расширение": the tab opens, but the page is not collected | Another extension may show its own panel on this site: Chrome then takes Datacol off the page. Turn such extensions off while collecting (`chrome://extensions`), or choose the browser "Мой Chrome": it has a separate profile. From 8.0.48 the log says so itself. |
| My Datacol 7 plugin | C# code inside the campaign works. A DLL plugin does not: see `../references/plugins-datacol8.md`. |

## What is possible

| Question | Answer |
|---|---|
| Phones of Telegram members or Instagram followers? | Only the ones people left open. Most hide them. |
| How many people can be collected from Telegram? | There is no fixed number: Telegram limits requests per account. The program waits and takes the next account if there are several. Do not shorten the pauses. |
| Does it solve captchas? | No robot checks. A captcha from a picture: the user types it, or an Antigate key of the user. "Мой Chrome" passes checks better, and the user can answer them in the window. |
| Can it collect 1688, Taobao or AliExpress? | Yes, from 8.0.51, through the paid service TMAPI with the user's own key: "Новая кампания" -> "Интернет-магазины" -> "Данные через сервис (TMAPI, Apify)". |
| Can it write to companies through the forms on their sites? | It fills the forms, the user sends each one: kind "Сообщения через формы сайтов" (from 8.0.54), see `choose-campaign.md`. |
| Will it work with site X? | Look for a ready sample first, then try 3-5 results. Never promise before a trial. |
| Is there a version for Mac or a server? | See `mac-and-server.md`. |

| Price, currency, ways to pay | The page https://www.web-data-extractor.net/buy; questions about payment go to support. Do not name prices yourself. |

If the answer is not here or in the other files of the skill, say so and send the user to support: https://t.me/datacol_support, support@web-data-extractor.net. The user group: https://t.me/datacol8. Help pages in Russian: https://www.web-data-extractor.net/help

The icon of the results window (title and taskbar, from 8.0.70): triangle = running, two bars = paused or waits for the person, square = stopped or finished.

If the user wants the campaign set up for them: from 8.0.69 the button "Прислать задачу" ("Send a task", "Aufgabe senden") at the top of the window sends the site and the needed data to support, the answer comes to the email of the account. Campaigns and collected data are not sent.

What to attach for support: a screenshot (Ctrl+Shift+S copies the window), the campaign file ("Экспорт кампании...", without passwords and proxies), the log line with the error and the page address, the version.
