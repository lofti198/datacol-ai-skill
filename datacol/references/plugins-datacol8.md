# Plugins in Datacol 8 and moving Datacol 7 plugins

Datacol 8 has three kinds of plugins. Pick the lightest one that does the job.

| Datacol 8 plugin | What it is | Who writes it | Where it lives |
|---|---|---|---|
| Dynamic C# plugin | C# code inside the campaign, compiled by Datacol 8 at start. Same as in Datacol 7 | you (the agent) or the user | inside the `.dc8` / `.par` |
| Loader plugin | a .NET 8 DLL that loads pages instead of the built-in HTTP loader or browser: its own browser engine, or its own page loader | the Datacol team (a paid job) | `Loaders\<name>\Datacol8.Loader.<Name>.dll` next to the program or in `%APPDATA%\Datacol8\Loaders\<name>\` |
| Campaign kind | a .NET 8 DLL with its own settings window, campaign file and run (Google Maps, Instagram, price monitoring, Telegram, YouTube subtitles) | the Datacol team (a paid job) | `Kinds\<Name>\` next to the program or in `%APPDATA%\Datacol8\Kinds\<Name>\` |

Compiled DLL plugins of Datacol 7 (the `IPlugin` / `pluginHandler` ones imported with "Импорт плагина") are a fourth thing: Datacol 8 does not load them at all.

## Dynamic C# plugins: write them yourself

Everything in `plugins.md` applies: same namespace `DatacolDynamicPluginNS`, class `DynamicPluginClass`, `using DynamicPluginData;`, same settings elements and `active` flag. The five kinds Datacol 8 runs:

| Plugin (settings window place) | Method | When |
|---|---|---|
| Field ("Сбор данных", the field, block "Плагин поля") | `public static string processDataFieldValue(string s, ItemInfo itemInfo, GlobalInfo globalInfo)` | each field value, after cutting and before the global replaces and Trim; `globalInfo.datarow` holds the fields already collected for the row |
| Links ("Навигация", block "Динамический плагин ссылок (C#)") | `public static List<string> processLinks(List<string> links, ItemInfo itemInfo, GlobalInfo globalInfo)` | the final link list of each page; from 8.0.59 `itemInfo.PageCode` holds the code of that page, so addresses can be built from values that are not links |
| Before export ("Экспорт") | `public static DataTable preExportData(DataTable dataTable, ItemInfo itemInfo, GlobalInfo globalInfo)` | each export batch; may change rows and columns, Excel and the custom format take the columns from its result |
| Finish ("Экспорт") | `public static object finishCampaign(DataTable dataTable, ItemInfo itemInfo, GlobalInfo globalInfo)` | once at the end with all rows (an empty table when the campaign exports page by page, as in Datacol 7) |
| Page loading ("Загрузка", loader type "Динамический плагин") | `public static string loadPage(string url, ItemInfo itemInfo, GlobalInfo globalInfo)` | instead of loading each page; returns the page code |

In `.dc8` the plugin sits in the same place as in `.par`, written as JSON, for example a field plugin:

```json
"fieldDynamicPluginEngineSetting": {
  "processDataFieldSetting": {
    "active": "true",
    "name": "price to number",
    "dllList": { "string": "System.dll" },
    "sourceCode": "using System;\r\nusing DynamicPluginData;\r\nnamespace DatacolDynamicPluginNS\r\n{\r\n    public class DynamicPluginClass\r\n    {\r\n        public static string processDataFieldValue(string s, ItemInfo itemInfo, GlobalInfo globalInfo)\r\n        {\r\n            return s.Replace(\" \", \"\");\r\n        }\r\n    }\r\n}",
    "methodName": "processDataFieldValue"
  }
}
```

In JSON the code is one string: escape `"` as `\"`, `\` as `\\`, line breaks as `\r\n`; no XML escaping. It is often easier to give the user the code and say where to paste it: the plugin block in the settings window, tick it on, paste, press "Проверить код" (compiles and lists errors with line numbers), then save. "Шаблон" puts a working template in the block.

Datacol 8 specifics:
- Compiled with the latest C#; Datacol 7 code (C# 5) compiles unchanged.
- Always available without listing them: `DynamicPluginData` (`ItemInfo`, `GlobalInfo`), `HtmlAgilityPack`. From `LowLevel.extra` only `strip_tags`, `sc`, `GetAllLines` exist: other `extra` calls in old code have to be rewritten in plain C#.
- Framework names in `dllList` (`System.dll`, `System.Data.dll`, `System.XML.dll` and the like) are accepted and skipped; other DLLs are looked up in `%APPDATA%\Datacol8\DynamicPluginLibs` (per campaign: `DynamicPluginLibs\campaigns\<campaign name>\`), then in the Datacol 7 `DynamicPluginLibs`. A DLL not found is a warning in the log. Such a DLL must work on .NET 8: an old .NET Framework library may fail at run time.
- Several threads call a plugin at once: keep static fields thread-safe.
- An exception or a `null` result leaves the value unchanged and writes the error with the plugin name and URL to the log; a plugin that does not compile is one error in the log at start. The run goes on in both cases.
- The Datacol 7 `loadProxy` plugin kind is not run (it was never run in Datacol 7 either).

## Datacol 7 DLL plugins: what each one becomes

Datacol 7 DLL plugins are recognised in a campaign by a file name in the "Плагин" fields (for example `D5Plugin_GoogleTranslateDemo.dll`). In Datacol 8 the campaign still opens; the plugin is skipped. Map each one like this and say plainly which case it is:

| Datacol 7 DLL plugin (`type`) | Settings field | What happens in Datacol 8 | Way forward |
|---|---|---|---|
| Field processing (`data_gather_plugin`): translation, spinner, price markup, phone from an image | field "Плагин" (`DataGatherPlugin`) | skipped, a warning in the log | **Usually the same job as a dynamic field plugin.** If the logic is simple (text changes, calculations, joining fields, a call to a plain HTTP API), write a `processDataFieldValue` plugin yourself. Paid services with logins, OCR, browser automation: offer the Datacol team's rework |
| Link gathering (`links_gather_plugin`) | "Навигация", `LinkGatherPlugin` | built-in link gathering is used instead, a warning in the log | filtering or changing links: a dynamic `processLinks` plugin. Links that must be computed from the page in a special way: often built-in link areas, regex or the browser loader do it; otherwise the Datacol team |
| Page loading (`load_page_plugin`, also before/after browser load): Chrome, CefSharp, scrolling, downloading CSV/XLSX | "Загрузка", loader "Плагин", `LoaderPlugin` | **the campaign does not start**: "Плагин загрузки ... не установлен" | first try the built-in browser loader (Edge or Chrome, with the browser scenario: clicks, scrolling, waiting, input); simple HTTP tricks: a dynamic `loadPage` plugin. A real custom loader (own browser engine, special protocol): a Datacol 8 loader plugin, made by the Datacol team |
| Before export (`pre_export_plugin`) | "Экспорт", "Плагин перед экспортом" (`ProcessFinishPlugin`) | skipped without a message | changing rows or columns: a dynamic `preExportData` plugin. Datacol 7 let this plugin cancel the export by returning `false`; `preExportData` cannot return false, but it can return an empty table |
| At the end (`finalize_plugin`) | "Экспорт", "Плагин в конце" (`FinalizePlugin`) | skipped without a message | a dynamic `finishCampaign` plugin (writing a file, calling a URL, sending results somewhere) |
| Export (`export_plugin`): Blogspot, VK album, custom sites | "Экспорт", plugin export (`ExportPlugin`, `ExportPluginPath`) | skipped, a warning in the log | first check the built-in exports: Excel, custom format, MySQL / MS SQL, WordPress, FTP, browser export scenario. Otherwise a `finishCampaign` or `preExportData` plugin can post the data; anything with logins, APIs with tokens or a visual config: the Datacol team |
| Start URLs (`starting_urls_plugin`) | "Навигация", `GetStaringUrlsPlugin` | skipped, a warning in the log | no dynamic equivalent. Often start URL formulas, a start URL file or a chain of campaigns (one campaign's column becomes the next one's start URLs) do it; otherwise the Datacol team |
| Data areas (`data_area_gather_plugin`) | "Сбор данных", areas plugin (`PluginToGatherAreas`) | skipped, a warning in the log | no dynamic equivalent: try "Диапазоны сбора" with XPath or regex; otherwise the Datacol team |
| File download (`load_files_plugin`) | field, file download plugin (`LoadFilePlugin`) | skipped, a warning in the log | Datacol 8 downloads field files itself (rules, folders, names, FTP): set that up; special download logic: the Datacol team |
| A whole job in a plugin (Wordstat, Avito phones, Google Maps-like tasks) | any | see the rows above | if a Datacol 8 campaign kind already does the job (Google Maps, Instagram followers, price monitoring, Telegram, YouTube subtitles), suggest it; a new kind is made by the Datacol team |

Rules for answering:
1. Never promise that a Datacol 7 DLL plugin will run in Datacol 8. It will not, in any form. Two need no rework: `D5Plugin_Chrome.dll` (Datacol 8 from 8.0.34 turns its scenario into a built-in browser scenario) and `D5Plugin_ContentParser.dll` (from 8.0.44 the built-in article text search does its job).
2. When a dynamic plugin or a built-in feature really does the same job, say so, write it, and tell the user what to check (the same rows and values as Datacol 7 on 10-20 results).
3. When it is not one to one (the table says "the Datacol team", or you are not sure the result will be the same), name exactly what does not move and why, and suggest ordering the rework from the Datacol team: support@web-data-extractor.net, https://t.me/datacol_support. Do not try to rebuild loader plugins or campaign kinds yourself: they are .NET 8 DLLs built against the program's own libraries.
4. Without the plugin source you cannot know what an old DLL did. Ask the user what the plugin did (or what the results looked like) before choosing a way forward.

## Checking a campaign for plugins

In the `.par` / `.dc8` look for non-empty values of: `loaderSetting/LoaderPlugin` with `LoaderType` = `PLUGIN`, `dns/LinkGatherPlugin`, `dns/GetStaringUrlsPlugin`, `ddgs/PluginToGatherAreas`, each `DataField/DataGatherPlugin` and `DataField/LoadFilePlugin`, `des/ExportPlugin` = `true`, `des/ProcessFinishPlugin`, `des/FinalizePlugin`. These are DLL plugins. Dynamic plugins are the `...Setting` blocks with `active` = `true` and `sourceCode`. List both for the user: what will work, what needs a dynamic plugin, what needs the Datacol team.
