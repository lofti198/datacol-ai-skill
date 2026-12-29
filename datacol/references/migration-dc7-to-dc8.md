# Moving from Datacol 7 to Datacol 8

Use this file to answer questions about switching from Datacol 7 to Datacol 8. Written for Datacol 8 version 8.0.57. Menu items and window texts are quoted exactly as the program shows them (in Russian). Answer the user in their language, in plain words.

## In short

1. Datacol 8 is installed next to Datacol 7 and changes nothing in it. Datacol 7 can stay.
2. The license is tied to an account: sign in to Datacol 8 with the email the Datacol 7 license was bought for.
3. At the first start Datacol 8 offers to copy the Datacol 7 campaigns itself.
4. Datacol 7 DLL plugins do not work in Datacol 8. Two of them are not needed any more, their campaigns work without the DLL: `D5Plugin_Chrome.dll` (browser scenario, from 8.0.34) and `D5Plugin_ContentParser.dll` (text of an article, from 8.0.44). Reworking plugins for Datacol 8 is a paid service of the Datacol team: send the user to support (contacts at the end).

## Installing

1. Installer: https://updates.web-data-extractor.net/datacol8/Datacol8-win-Setup.exe
2. The installer is not signed yet, so Windows SmartScreen may warn. The user clicks "Подробнее", then "Выполнить в любом случае" (wording as Windows shows it, may differ by Windows version).
3. Datacol 8 finds new versions itself and asks whether to update; by hand: "Программа" -> "Настройки программы..." -> "Обновления и поддержка" -> "Проверить обновления".
4. Campaigns that load pages through a browser need Microsoft Edge or Google Chrome installed. Without them browser campaigns do not start.

Datacol 8 keeps its files apart from Datacol 7, in `%APPDATA%\Datacol8`; campaigns are in `%APPDATA%\Datacol8\Campaigns`.

## Sign-in and license

1. At start Datacol 8 asks to sign in: with Google or with a code sent by email.
2. Sign in with the email the Datacol 7 license was bought for: the license is found by it, no code needed.
3. Bought Datacol 7 for a different email: open "Программа" -> "Лицензия...", click "Покупали Datacol 7 на другую почту?", enter the activation code from the purchase email and click "Привязать код". The license moves to the signed-in account.
4. The Datacol 7 license file (`license.dat`) is not needed: Datacol 8 does not use it. Never open or copy license files anyway.

Without a license Datacol 8 works as a demo: it collects everything, but after the first 100 rows every value longer than 7 characters is cut and ends with `***`.

Do not try to solve license problems yourself (blocked license, code does not bind): send the user to support.

## Moving campaigns

### All at once

At the first start, when Datacol 8 has no campaigns yet and Datacol 7 campaigns exist on the computer, the program asks: "Найдены кампании Datacol 7: N. Скопировать их в Datacol 8? В Datacol 7 они останутся без изменений." "Да" copies them with their folders.

The question is asked once. Later, or for campaigns added to Datacol 7 afterwards: right-click the campaign tree, "Скопировать кампании из Datacol 7". Campaigns that already exist in Datacol 8 are not overwritten. Datacol 7 campaigns stay untouched.

Datacol 8 looks for Datacol 7 campaigns in `%APPDATA%\Datacol7-64\Campaigns` and `%APPDATA%\Datacol7\Campaigns`.

### One campaign

Right-click a folder in the tree, "Импорт кампании...", pick the `.par` file. Dragging a `.par` from Explorer into the tree works too. If `<name>_references.zip` lies next to it (Datacol 7 exported dynamic plugin libraries that way), the libraries come along.

### The new file format

Datacol 8 stores web parser campaigns as `.dc8` (JSON with the same settings tree as the `.par`). On import a `.par` becomes a `.dc8`.

A `.par` copied into the campaigns folder by hand shows in the tree; opening its settings or starting it asks: "Это кампания Datacol 7 (.par). Чтобы открыть или запустить ее, переведите ее в формат Datacol 8 (.dc8)..." The original stays next to it as `<name>.par.bak`.

Back to Datacol 7: right-click the campaign, "Экспорт кампании...", file type "Кампании Datacol 7 (*.par)".

## What moves over

1. All campaign settings: loading, navigation, data fields, export, browser scenarios.
2. Dynamic plugins (C# code written in the campaign settings). Datacol 8 compiles them itself; Datacol 7 plugin code compiles without changes. Libraries (DLLs) of such plugins are searched in `%APPDATA%\Datacol8\DynamicPluginLibs`, then in the `DynamicPluginLibs` folder of Datacol 7.
3. Schedules, the command line `config="....par"` and campaign chains that point to a `.par`: once the `.par` is converted, Datacol 8 finds the `.dc8` with the same name.

## What does not move over

1. **Datacol 7 DLL plugins** (installed with "Импорт плагина" and picked in the "Плагин" lists: loader, field, link, start URL and export plugins). They are built for Datacol 7 and do not work in Datacol 8. The campaign runs, the plugin is skipped with a warning in the log. If the plugin loaded the pages, the campaign does not start. **Reworking plugins for Datacol 8 is a paid service of the Datacol team: send the user to support.** Do not promise to port a DLL plugin yourself; you may offer to check whether the job can be done with XPath, regex or a dynamic plugin instead.
2. **Queue and history** (the `.db` file next to the `.par`) are not copied. To continue an unfinished run, copy `<name>.db` by hand into the Datacol 8 folder where `<name>.dc8` is. Datacol 8 continues from the Datacol 7 queue.
3. **Datacol 7 program settings**: proxy lists and program options. They are set again in Datacol 8. The schedule moves separately: in the "Расписание" window press "Импорт из Datacol 7...": it takes the tasks of the Windows scheduler and the inner schedule of Datacol 7. Nothing found and Datacol 7 was started as administrator: start Datacol 8 the same way once and repeat. Imported tasks are added switched off; the user turns on the needed ones once the campaigns are in Datacol 8.
4. **Proxy checker campaigns** (`.prch`) do not open. Datacol 8 has its own kind "Проверка прокси" (`.pxc`).
5. **Export by an Internet Explorer scenario**: skipped in Datacol 8. Use export by a browser scenario (Edge or Chrome) instead.

## If something does not work

1. A campaign with a DLL plugin, a campaign that collects something else than in Datacol 7, or one that does not start: ask the user to write to support and attach the campaign file.
2. If Datacol 8 showed an error window: attach `%LOCALAPPDATA%\Datacol8-data\errors.log`.

Support: support@web-data-extractor.net, https://t.me/datacol_support

## Not checked yet

Everything above was checked against the Datacol 8 source code, not by hand in the installed program. If the user sees something different in the program, trust what they see and say the guide may be outdated.
