# Datacol C# plugins

Plugins are C# source code stored inside the `.par` file and compiled by Datacol at start. Each plugin setting looks like this:

```xml
<processDataFieldSetting>
  <active>true</active>
  <name>data field process plugin</name>
  <dllList><string>System.dll</string></dllList>
  <sourceCode>... C# code, XML-escaped (&lt; &gt; &amp;) ...</sourceCode>
  <loadDllFromPluginSubfolder>false</loadDllFromPluginSubfolder>
  <dllListToIgnoreLoad />
  <dynamicGUID />
  <methodName>processDataFieldValue</methodName>
</processDataFieldSetting>
```

Rules:
- Keep `using DynamicPluginData;`, `namespace DatacolDynamicPluginNS`, class `public class DynamicPluginClass`, and the exact static method name and signature.
- Add every assembly you use to `dllList`: `System.dll` always; `System.Data.dll` for `DataTable`; `System.XML.dll` / `System.Xml.Linq.dll` for XML; `System.Core.dll` for LINQ.
- Inside `sourceCode` the code must be XML-escaped: `List<string>` becomes `List&lt;string&gt;`, `&&` becomes `&amp;&amp;`. Alternatively wrap it in `<![CDATA[ ... ]]>` if Datacol keeps it (check by reopening the campaign).
- `active` must be `true`, otherwise the code is ignored.
- Never throw from a plugin on bad input: return the original value instead, or one bad page can stop the run.

## Signatures

| Plugin | Where | Method |
|---|---|---|
| Field | each `DataField/fieldDynamicPluginEngineSetting/processDataFieldSetting` | `public static string processDataFieldValue(string s, ItemInfo itemInfo, GlobalInfo globalInfo)` |
| Link processing | `dynamicPluginEngineSetting/processLinkSetting` | `public static List<string> processLinks(List<string> links, ItemInfo itemInfo, GlobalInfo globalInfo)` |
| Pre-export | `preExportDataProcessSetting` | `public static DataTable preExportData(DataTable dataTable, ItemInfo itemInfo, GlobalInfo globalInfo)` |
| Finish campaign | `finishPluginSetting` | `public static DataTable finishCampaign(DataTable dataTable, ItemInfo itemInfo, GlobalInfo globalInfo)` |
| Page load | `LoadPagePluginSetting` | `public static string loadPage(string url, ItemInfo itemInfo, GlobalInfo globalInfo)` (returns page code) |
| Proxy load | `LoadProxyPluginSetting` | `public static List<string> loadProxy(List<string> proxyList, string filePath, bool isItList, bool isItRandom, bool isItInit, List<string> actualProxyList)` |

The same five campaign-level plugins also exist inside `loaderSetting/LoaderDynamicPluginEngineSetting` and `des/ExportLoaderSetting`.

`ItemInfo` and `GlobalInfo` come from Datacol (`DynamicPluginData`). Their members are not documented here: do not rely on members you have not seen in a working campaign. `s` is the field value after XPath/regex/replaces.

## Examples

Price: keep digits and one decimal separator.

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using System.Text.RegularExpressions;
using DynamicPluginData;

namespace DatacolDynamicPluginNS
{
    public class DynamicPluginClass
    {
        public static string processDataFieldValue(string s, ItemInfo itemInfo, GlobalInfo globalInfo)
        {
            if (string.IsNullOrEmpty(s)) return s;
            string v = Regex.Replace(s, @"[^\d,\.]", "").Replace(',', '.');
            int last = v.LastIndexOf('.');
            if (last > 0) v = v.Substring(0, last).Replace(".", "") + v.Substring(last);
            return v;
        }
    }
}
```

Markup: price plus 20 percent.

```csharp
public static string processDataFieldValue(string s, ItemInfo itemInfo, GlobalInfo globalInfo)
{
    double p;
    if (!double.TryParse(s.Replace(',', '.'), System.Globalization.NumberStyles.Any,
        System.Globalization.CultureInfo.InvariantCulture, out p)) return s;
    return Math.Round(p * 1.2, 2).ToString(System.Globalization.CultureInfo.InvariantCulture);
}
```

Links: drop query strings and duplicates.

```csharp
public static List<string> processLinks(List<string> links, ItemInfo itemInfo, GlobalInfo globalInfo)
{
    var result = new List<string>();
    foreach (var l in links)
    {
        var u = l.Split('?')[0];
        if (!result.Contains(u)) result.Add(u);
    }
    return result;
}
```

Pre-export: remove rows without a price (needs `System.Data.dll` in `dllList`).

```csharp
public static DataTable preExportData(DataTable dataTable, ItemInfo itemInfo, GlobalInfo globalInfo)
{
    if (!dataTable.Columns.Contains("цена")) return dataTable;
    for (int i = dataTable.Rows.Count - 1; i >= 0; i--)
        if (string.IsNullOrWhiteSpace(Convert.ToString(dataTable.Rows[i]["цена"])))
            dataTable.Rows.RemoveAt(i);
    return dataTable;
}
```

Column names in `DataTable` are the `DataFieldName` values.
