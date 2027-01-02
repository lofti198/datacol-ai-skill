# .par format reference

A `.par` file is XML, UTF-8 (usually with BOM), root `RunningCampaignSettingsParser` with `xsd`/`xsi` namespace declarations. Booleans are `true`/`false`. Lists are written as repeated `<string>` children. Empty values are self-closing tags (`<ProxyList />`). Keep every element: Datacol deserializes the whole structure.

Open `examples/example.par` next to this file to see every node in context.

## Common building blocks

### Match rules (used for link pages, data pages, link filter, field values)

```xml
<PageUrlToGatherDataFromMatchRules>
  <ExistStrings><string>/product/</string></ExistStrings>
  <ExistStringsAllMustBe>false</ExistStringsAllMustBe>   <!-- false: any of ExistStrings is enough -->
  <NotExistStrings><string>.jpg</string><string>/cart</string></NotExistStrings>
  <NotExistStringsAllMust>true</NotExistStringsAllMust>
  <isRegex>false</isRegex>                                <!-- true: strings are regexes -->
</PageUrlToGatherDataFromMatchRules>
```

Empty `ExistStrings` means "any URL". `NotExistStrings` excludes URLs containing any listed string.

### Replace

```xml
<Replace>
  <Source>&amp;nbsp;</Source>
  <Dest>%SPACE%</Dest>      <!-- %SPACE% = one space; empty Dest = delete -->
  <IsRegex>false</IsRegex>
  <Active>true</Active>
</Replace>
```

Used in `FieldReplaces` (one field), `GlobalReplacesAfterDataGather` (all fields), `AfterLoadGlobalReplaces` (raw page code after loading).

## Top level

| Node | Meaning |
|---|---|
| `WaitingTime` | How long a free thread waits for new links in the queue, ms (default 5000); when nothing comes, the run ends. Datacol 8 from 8.0.58 ends a run right after its last page, so the setting changes nothing there and is not in the window. Not a pause between requests: that is `dbs/Interval` and `dbs/IntervalTo`, in seconds |
| `ThreadNumber` | Parallel threads. Lower it (1-3) for sites that block |
| `settingsFileFullPath` | Filled by Datacol, leave empty |

## loaderSetting (page loading)

| Node | Meaning / typical values |
|---|---|
| `LoaderType` | `STANDARD` (HTTP), `BROWSER` (built-in Chromium), `PLUGIN` (C# load plugin). Seen in real campaigns; check the UI if unsure |
| `UseCefsharpAsLoader` | `true` = use the built-in Chromium (CefSharp) browser engine. Datacol 7 only: Datacol 8 needs just `LoaderType` = `BROWSER` and takes `BrowserEngine` |
| `DisableImages`, `DisableJavascript` | Browser options. Keep JS on for modern sites |
| `ShowBrowserForm` | Show the browser window while parsing (useful for debugging) |
| `PhoneView` | Datacol 8 from 8.0.55, only with the browser: `true` = pages open as on an Android phone (screen, touch, user agent). The mobile version has other XPaths |
| `BrowserApplicationWaitTimeout` | Seconds to wait for the browser page |
| `ConnectTimeout` | Seconds for HTTP connect |
| `LoadNumber` | Load attempts per page |
| `CachePages`, `CacheFolderPath` | Save loaded pages to a local cache, `Documents\Datacol_Cache\<site>`; the next run takes them from there. Before 8.0.61 similar addresses (`item?1`, `item/1`) could get each other's page: update, or turn it off. From 8.0.62 the campaign settings have "Открыть папку кэша" and "Очистить кэш" (the sites of this campaign) next to this switch, and the program settings have "Очистить весь кэш". From 8.0.63 the "Тест" buttons use the cache too, except the loading test |
| `UserAgents`, `UserAgentUsingOrder` | List of UA strings, `RANDOM` or in order |
| `HttpHeaders` | Extra request headers |
| `HttpCodesSuccess` | HTTP codes treated as success besides 200. Careful: adding 403/429 here makes block pages count as normal pages |
| `HandleCookies`, `SaveCookiesToFile`, `CookiesSavePath` | Cookie handling |
| `AuthMode`, `AuthCookies` | Login handling (`no` when not needed) |
| `UseProxy`, `ProxySourceOption`, `ProxyList`, `ProxyFilePath`, `GetProxyMode` | Proxies. List format one per line, usually `host:port` or `host:port:login:password` |
| `RunScenario`, `ScenarioBlockList` | Browser scenario: scroll, click, wait, type. See below |
| `AfterLoadGlobalReplaces` | Replaces applied to the raw page code right after loading |
| `LoaderEncoding` | Force page encoding if text is garbled. From 8.0.71 the encoding named by the page itself wins over a missing or ISO-8859-1 server header, so update first |
| `LoaderDynamicPluginEngineSetting` | Plugins used by the loader (same five as campaign level) |

### Browser scenario block

```xml
<ActionBlockSetting>
  <Name>scroll data</Name>
  <actionSettingList>
    <BrowserActionSettingBase xsi:type="ScrollBrowserSettingBase">
      <Name>SCROLL</Name><browserActionType>SCROLL</browserActionType>
      <Iterative>false</Iterative><Xpath /><ScrollAttempts>3</ScrollAttempts>
    </BrowserActionSettingBase>
  </actionSettingList>
  <executionConditionSettingList>
    <!-- run the block only while the number of matching elements keeps changing -->
    <ExecutionConditionUnitSettingBase xsi:type="WebElementCountDifferenceConditionUnitSetting">
      <Name>DATA_ELEMENT_COUNT_DIFFERENCE</Name><type>WEB_ELEMENT_COUNT_DIFFERENCE</type>
      <On>true</On><Xpath>//span[@itemprop='name']</Xpath><Positive>true</Positive>
    </ExecutionConditionUnitSettingBase>
  </executionConditionSettingList>
  <On>true</On><CriticalBlock>false</CriticalBlock>
  <PauseAfterExecution>3000</PauseAfterExecution><RandomDeviationRadius>1000</RandomDeviationRadius>
</ActionBlockSetting>
```

Other action and condition types exist (click, input, wait for element). Build them in the Datacol UI and copy the XML if you need the exact type names.

## dns (link collection)

| Node | Meaning |
|---|---|
| `StartingUrlsList` | Start URLs |
| `GetStartingUrlsFromFileOrList` | `UrlFromList` or from file (`StartingUrlsFilePath`). Ranges `{1,5}` and the formula work only with the list; from 8.0.71 the window hides them for a file (from 8.0.72 the list too; "Показать список" next to the file shows its addresses) and the log warns about a range in the file |
| `GenerateStartingUrls`, `StartingUrlsUseFormula`, `FormulaForStaringUrlGeneration` | Generate start URLs by formula (page numbers, search terms). With `GenerateStartingUrls` on, `{1,5}` in a start URL gives 1 to 5, `{0,100,20}` counts by 20; only Datacol 8, from 8.0.68: `{а-я}`, `{a-z}` or a part such as `{а-г}` gives an address per letter |
| `Depth` | Link depth from start pages |
| `PageUrlToGatherLinksFromMatchRules`, `PageCodeToGatherLinksFromMatchRules` | On which pages (by URL / by page code) to collect links |
| `GatherLinksMode` | `all`, `IN` (same site only), `OUT` (other sites), `notcollect`; small or capital letters do not matter |
| `MatchStringList` (in `dns` and in `ddgs`) | Short form of the address rule: the page address must contain one of the lines. The full form is `PageUrlToGather...MatchRules` |
| `GatherLinksAreaXPathes` | XPaths of link areas or links themselves. Empty = whole page |
| `GatherLinksAreaRegexes` | Same with regex |
| `NaviLinkFilter` | Filter for collected links |
| `CutAfterSharp` | Drop `#...` from links (recommended true) |
| `PreprocessBasicLinkReplaceRegex`, `linkCutStrings` | Clean or cut links (remove tracking params) |
| `LinkGatherTestString` | URL used by the link-collection test button |

## ddgs (data collection)

| Node | Meaning |
|---|---|
| `PageUrlToGatherDataFromMatchRules`, `PageCodeToGatherDataFromMatchRules` | Which pages are data pages |
| `RangesMode` | `ALL_PAGE` (one row per page) or `AREAS` (one row per block) |
| `RangeHarvestXpathes`, `RangeHarvestRegexes` | Blocks for `AREAS` mode |
| `RangeSelectMode` | Which blocks to take: `ALL`, or a range |
| `GlobalReplacesAfterDataGather` | Replaces for all fields |
| `DataGatherTestingString` | URL used by the data test button |
| `DataFields` | List of `DataField` |

### DataField

| Node | Meaning |
|---|---|
| `DataFieldName` | Column name |
| `FieldType` | `standard`; `static` (in AREAS mode: taken from the whole page, same for every row); `spec` (special value, see `SpecValueType`) |
| `SpecValueType` | For `spec` fields: `URL` (page URL), `DOMAIN`, `PAGECODE` (whole page code), `AREACODE` (code of the range), `LOAD_DATE`, `LOAD_TIME`, `URLLAST` (last URL), `LINK_TO_REFERER`, `RESP_CODE`; `ARTICLE` = main text of the page, only Datacol 8 from 8.0.40. Ignored for standard fields |
| `Xpathes` | XPath list. Several entries = alternatives |
| `CutStrings` | Regex list applied to the XPath result (or to the page code if no XPath). Value = group `CutStringsRegexGroup` (default 0 = the whole match; set 1 for the first capture group) |
| `SearchRegexInXpathResults` | Apply regex inside XPath results |
| `TagsProcessingMode` | `REMOVE` (strip tags), `SAVE` (keep HTML), `SAVE_SPECIFIED` (keep the tags in `AllowedTags`); `SPECS` = characteristics of a product, name and value, only Datacol 8 |
| `FieldReplaces` | Replaces for this field |
| `StaticFieldValueSelectMode`, `StaticFieldValuesUniteString` | When XPath finds several nodes: which to take (`ALL`, `FIRST`, `LAST`, range) and the join string |
| `FieldNecessary` | `true`: row is dropped if the field is empty. Use only for 1-2 key fields (name, URL) |
| `ValueNotEmpty`, `ValueMatchRules` | Value checks |
| `DefaultValue` | Value when nothing is found |
| `DownloadFiles`, `DownloadableExtensions`, `DownloadFolder`, `ReturnValue` | Download images/files found in the field; return full URL or local path (`FULL_VALUE`, `VIRTUAL_PATH`, `LOCAL_PATH`, `REMOTE_PATH`). From 8.0.70 the value may be just the address of a document (PDF, archive); before that only of a picture, other files needed `href="..."` in the value. A folder per product: `DownloadFileFolderGenerationMode` = `FORMULA`, `DownloadGenerationFileFolderFormula` = `%Name%` (fields to the left) |
| `fieldDynamicPluginEngineSetting` | C# plugin for this field (`processDataFieldValue`) |

## des (export)

| Node | Meaning |
|---|---|
| `ExportExcel`, `ExcelFilenameGenerationFormula`, `ExcelSaveFolder` | Excel export |
| `ExportCustom`, `CustomFormatGenerationFormula`, `CustomFormatFilenameGenerationFormula`, `SaveWin1251` | Text export by template (CSV, XML, anything). `<PUTONCE>header</PUTONCE>` is written once; `%field name%` is replaced with values; `<DC_CRREP>` is a line break (before 8.0.72 a tag typed by hand, without a real line break after it, made the rows run together) |
| `CustomFormatFileFtpUpload`, `FtpServer`... | Upload the file to FTP |
| `ExportMySQL`, `ExportWP`, `ExportPlugin` | Database, WordPress, plugin export |
| `RuntimeExport` | Export rows during the run, not only at the end |
| `RewriteFile`, `ExcelAddDatetimeToFilename` | File naming |

## dbs (run control)

| Node | Meaning |
|---|---|
| `PagesPerParsing`, `ResultsPerParsing` | Limits per run (0 = no limit). Handy for test runs |
| `MaximumDemoResults` | How many last rows the program window shows (Datacol 8: "Результатов в окне программы"). It does not limit the collection |
| `ValidRegexes` | Page is valid only if its code matches (for example a footer id). Protects from saving block pages |
| `InvalidRegexes` | Page is invalid if its code matches (captcha or block text) |
| `ReputPagesToQueue`, `MaxQueueReputs` | Put failed/invalid pages back into the queue, max retries |
| `MaxErrorsTillStop` | Stop after N errors (0 = never) |
| `HandleHistoryAndQueue`, `ClearHistoryAfterSession`, `ClearQueueAfterSession`, `StartingUrlAlways` | History/queue: with history kept, already processed URLs are skipped next run |
| `SendCampaignFinishNotification`, `SMTP*` | E-mail notifications |
