# Which campaign for which task

| The user wants | Take |
|---|---|
| Goods, ads, articles, any data from a site | Site parser; first look at the ready samples in the campaign tree |
| Companies of a city: phones, addresses, sites | "Организации из Google Maps" or "Организации из Яндекс Карт" |
| Emails and phones from company sites | Maps first, then a chain: column with the site -> the sample parser `email-parser` or `phone-parser` |
| To know at once about new ads or goods on a site | Site parser that remembers pages + schedule + Telegram: `recipes.md`, sample `olx.ua-novye` |
| Prices of competitors for my goods | "Мониторинг цен" |
| New purchase prices from supplier files | "Мониторинг цен" with "Прайсы поставщиков"; for the JTL-Wawi shop system "Цены поставщиков для JTL-Wawi" |
| Columns (price, city, phone) out of free text: posts, ads, descriptions | "Данные из текста (нейросеть)", often as the second campaign of a chain |
| Posts and comments of Telegram channels, who writes there | "Сообщения каналов и групп Telegram" |
| Members of a Telegram group | "Участники групп Telegram" |
| Followers of an Instagram profile | "Подписчики Instagram" |
| Text of YouTube videos | "Субтитры YouTube" |
| New posts in a Telegram channel, WordPress blog, Facebook or Instagram | "Публикация постов" |
| Upload videos to my YouTube channel | "Публикация видео на YouTube" |
| Descriptions or tags for product pictures | "Данные из текста (нейросеть)" with "Смотреть картинки" |
| Are my pages in Google and Yandex | "Проверка индексации" |
| Which proxies work, and open the needed site | "Проверка прокси" |

## Ready samples in the campaign tree

They are copied into the campaigns folder at the first start. Offer one before building a parser: the user changes the start pages and runs it. State of the check: 24 December 2026; sites change, so test with 3-5 results first.

| Folder | Samples | Notes |
|---|---|---|
| root | demo | laptops of a test shop, the quickest first run |
| ad-parsers | auto.ria.com, olx.ua, olx.ua-novye, olx.pl, craigslist.org, work.ua-jobs, farpost.ru, autoscout24.de, kleinanzeigen.de-novye | auto.ria opens the phone with a click; olx.ua-novye and kleinanzeigen.de-novye watch for new ads and send them to Telegram; olx.pl comes without phones; farpost.ru needs its pauses, the site blocks fast requests |
| contact-parsers | zoon.ru, herold.at, golocal.de, yandex-directory, email-parser, phone-parser, 11880.com | zoon.ru takes everything from the list pages and needs its pauses; 11880.com is set to "Мой Chrome", the site refuses a plain browser; not tested yet that way |
| content-parsers | articles-parser, content-by-urls, forum-parser, wikipedia.org | forum-parser is made for XenForo forums (start: mmgp.com) |
| news-parsers | interfax.ru | before 8.0.40 it was newsru.com, a site without news since 2021 |
| seo-parsers | title-keywords-description-h1-h2-h3, whois, google-search | whois takes domains, one per line; google-search is set to "Мой Chrome", a robot check is answered by the user |
| shop-parsers | rozetka.com.ua, amazon.com-tovar, ebay.com, etsy.com | ebay needs a visible browser window; etsy is set to "Мой Chrome", the site refuses a plain browser; not tested yet that way |

herold.at is an Austrian and golocal.de a German directory. From 8.0.40 the program updates the samples the user has not changed and adds new ones; a changed sample stays as it is. VK, AliExpress and Taobao samples are not shipped.

## Kinds: input and settings

Common to all kinds except the parser: `ExportExcel`, `ExcelFolder`, `ExportTelegram`, `ExportGoogleSheets`, `ExportGoogleDocs`, and the same `des/...` settings as in the parser for the own format, FTP, MySQL and WordPress. `ResultsLimit` stops after so many rows where the kind has it.

Every kind has its own file with its own root element. Create them in the program or with the MCP tool `create_campaign`, not by hand. Exact paths and values of all settings: `get_campaign`.

| Kind (id) | File | Input, one per line | Main settings | Needs |
|---|---|---|---|---|
| Парсер сайтов (`parser`) | `.dc8` | start pages | fields, links to follow, browser, export | for sites that build pages with JavaScript: the browser |
| Организации из Google Maps (`google-maps`) | `.gmaps` | search queries: кафе, стоматология | `Center` (from 8.0.40 also a city name: `Минск, Беларусь`), `RadiusKm`, `CellKm`, `Language`, pause | Edge or Chrome |
| Организации из Яндекс Карт (`yandex-maps`) | `.ymaps` | search queries | `Center`, `RadiusKm`, `CellKm`, pause (15-30 seconds by default, do not shorten it) | Edge or Chrome |
| Мониторинг цен (`price-monitor`) | `.pmc` | a table from Excel: product, our price or our link, then links of competitors | `MatrixFile`, `Rules` (price XPath for a site), `PriceLists` (supplier files), `SuggestPrice`, `BelowPercent`, `MinMarkup`, `Rounding`, `SkipOutOfStock`, `TrackChanges`, `KeepDates` | - |
| Цены поставщиков для JTL-Wawi (`supplier-prices`) | `.spc` | none, two files in the settings | `PriceFile`, `ArticleFile`, `Discount1`, `UpdateSales` | an article export from JTL |
| Данные из текста (`ai-text`) | `.ait` | texts, or a table from Excel, or the results of the previous campaign | `Fields` ("Цена: число", one per line), `Several`, `TextsFile`, `TextColumns`, `Pictures`, `PictureColumn` (from 8.0.42), `Provider`, `Model`, `RowsLimit` | the user's own key of an AI service: "Программа" -> "Ключи AI..." |
| Сообщения Telegram (`telegram-messages`) | `.tgc` | channels and groups | `Days` or `DateFrom`/`DateTo`, `Keywords`, `ExcludeWords`, `OnlyNew`, `Comments`, `DownloadMedia`, `AuthorsReport` (who wrote and how many messages) | own Telegram account, api_id and api_hash |
| Участники Telegram (`telegram-members`) | `.tgm` | groups | `FromMessages`, `Unique`, `SkipBots` | the same |
| Подписчики Instagram (`instagram-followers`) | `.igf` | profiles | `FollowersLimit`, `Contacts`, pauses | own Instagram accounts, signed in through the browser window |
| Субтитры YouTube (`youtube-subtitles`) | `.yts` | videos, playlists, channels | `Languages`, `AutoSubtitles`, `ByPhrases` | the yt-dlp program |
| Публикация постов (`social-posts`) | `.psc` | posts, or a table with the columns "Текст" and "Картинка", or the results of the previous campaign | `Template` (`%Название%`), `PictureWords` (from 8.0.43), `Telegram` + `TelegramChannel`, `WordPress` + `WordPressSite` and others, `Facebook`, `Instagram`, `ShowFirst`, `MaxPosts`, pause in minutes | Telegram: the bot of the program as an admin of the channel; WordPress: an application password; Facebook and Instagram: sign-in in Chrome |
| Публикация видео на YouTube (`youtube-upload`) | `.ytu` | video files or a folder; after `|` title, description, tags, time | `ClientFile`, `Privacy` (`private` by default), `Tags`, `Category`, `Again` | the user's own Google access file (JSON), steps: https://www.web-data-extractor.net/help/publikaciya-na-youtube |
| Проверка индексации (`index-check`) | `.ixc` | pages or a sitemap address | `Google`, `Yandex`, `Limit`, `PauseFrom`, `PauseTo` | Google Chrome |
| Проверка прокси (`proxy-check`) | `.pxc` | proxies: `host:port` or `host:port:login:password` | `FromSet`, `Type`, `Site`, `SaveTo` | - |

Good to know:
- **Maps:** columns are the name, category, address, phone, site, rating, number of reviews, opening hours, coordinates and link; Yandex Maps also gives social networks. Texts of reviews and e-mails are not collected (for e-mails: a chain with `email-parser`).
- **Telegram:** a closed group or channel works only if the user's account is already in it; the input is then its invite link or a link to any message there. Members are visible only when the group shows them.
- **Index check:** opens Google Chrome with a separate Datacol profile. If the search engine asks to confirm that the user is not a robot, the user answers in the window within 5 minutes and the check goes on. "Не проверено" means the search engine did not answer, it does not mean "not in the index".
- **Data from text:** the texts are sent to the AI service the user chose, and the service charges for it. Suggest `RowsLimit` 5-10 for the first try. Texts that were already read are not sent again.
- **Proxy check:** "Сохранить рабочие в набор" stores the working proxies as a set that any campaign can choose.
- **Publishing posts:** `ShowFirst` is on by default: the program shows each post and asks. Leave it on, and never answer that question yourself: ask the user about every post. A post is not published twice. Facebook and Instagram do not allow automatic actions and may restrict the account: few posts, long pauses. WordPress posts are drafts by default (`WordPressDraft`).
- Accounts, keys, proxies with passwords and codes are entered by the user in the program. Never ask for them in chat.
