# Which campaign for which task

| The user wants | Take |
|---|---|
| Goods, ads, articles, any data from a site | Site parser; first look at the ready samples in the campaign tree |
| Goods, cars, flats from a list, without opening each page | A ready sample that reads the list: `allegro.pl-katalog`, `otomoto.pl`, `olx.kz`, `kaspi.kz`, `avito.ru-nedvizhimost` |
| Goods of 1688, Taobao, Tmall, AliExpress; Prom.ua, ВсеИнструменты.ру, Technodom.kz, Otto.de, Kolesa.kz, 11880.com when the site lets no program in | "Данные через сервис (TMAPI, Apify)" (from 8.0.51): a paid service gives the data by the user's own key |
| Tenders of Kazakhstan and Russia | Samples in `tender-parsers` |
| Companies of a city: phones, addresses, sites | "Организации из Google Maps" or "Организации из Яндекс Карт" |
| Emails and phones from company sites | Maps first, then a chain: column with the site -> the sample parser `email-parser` or `phone-parser` |
| To know at once about new ads or goods on a site | Site parser that remembers pages + schedule + Telegram: `recipes.md`, sample `olx.ua-novye` |
| Prices of competitors for my goods | "Мониторинг цен" |
| New purchase prices from supplier files | "Мониторинг цен" with "Прайсы поставщиков"; for the JTL-Wawi shop system "Цены поставщиков для JTL-Wawi" |
| Columns (price, city, phone) out of free text: posts, ads, descriptions | "Данные из текста (нейросеть)", often as the second campaign of a chain |
| Posts and comments of Telegram channels, who writes there | "Сообщения каналов и групп Telegram" |
| Members of a Telegram group | "Участники групп Telegram" |
| Which Telegram channels and groups exist on a topic | "Поиск каналов и групп Telegram" (from 8.0.44) |
| Reviews of places with texts and the owner's replies | "Отзывы Google Maps" (from 8.0.44) |
| Followers of an Instagram profile | "Подписчики Instagram" |
| Text of YouTube videos | "Субтитры YouTube" |
| Videos of a channel or of a search with views and dates; channels with subscribers | "Видео и каналы YouTube" (from 8.0.44) |
| Comments under YouTube videos | "Комментарии YouTube" (from 8.0.44) |
| New posts in a Telegram channel, WordPress blog, Facebook or Instagram | "Публикация постов" |
| Upload videos to my YouTube channel | "Публикация видео на YouTube" |
| Descriptions or tags for product pictures | "Данные из текста (нейросеть)" with "Смотреть картинки" |
| Are my pages in Google and Yandex | "Проверка индексации" |
| Which proxies work, and open the needed site | "Проверка прокси" |

## Ready samples in the campaign tree

They are copied into the campaigns folder at the first start. Offer one before building a parser: the user changes the start pages and runs it. State of the check: 24-27 December 2026; sites change, so test with 3-5 results first.

| Folder | Samples | Notes |
|---|---|---|
| root | demo | laptops of a test shop, the quickest first run |
| ad-parsers | avito.ru-nedvizhimost, olx.kz (both from 8.0.45), otomoto.pl (from 8.0.46), auto.ria.com, olx.ua, olx.ua-novye, olx.pl, craigslist.org, work.ua-jobs, farpost.ru, autoscout24.de, kleinanzeigen.de-novye; from 8.0.47: cian.ru, realty.yandex.ru, sutochno.ru, youla.ru, drom.ru, dom.ria.com, domovita.by, mobile.de, hh.ru-vakansii, hh.ru-rezume, robota.ua; from 8.0.49: avito.ru (any section), superjob.ru; from 8.0.50: auto.ru; from 8.0.53, Germany: immowelt.de, wg-gesucht.de; Austria: willhaben.at (any goods), willhaben.at-nedvizhimost, autoscout24.at, immobilienscout24.at, karriere.at (jobs); Serbia: polovniautomobili.com (cars), halooglasi.com, 4zida.rs, nekretnine.rs (flats), poslovi.infostud.com (jobs) | auto.ria opens the phone with a click; olx.ua-novye and kleinanzeigen.de-novye watch for new ads and send them to Telegram; olx.pl comes without phones; farpost.ru needs its pauses, the site blocks fast requests, and from 8.0.53 it waits while the user passes the robot check; auto.ru is set to "Мой Chrome"; the German, Austrian and Serbian ones read the list and do not open the ads, of them only nekretnine.rs gives phones |
| contact-parsers | zoon.ru, herold.at, golocal.de, yandex-directory, yandex-directory-contacts (from 8.0.45), email-parser, phone-parser, 11880.com; from 8.0.47: yp.ru, uslugi.yandex.ru, booking.com, ostrovok.ru, kompra.kz-bin; from 8.0.53: gelbeseiten.de, dasoertliche.de | yp.ru clicks to show each phone, about half a minute a page; booking.com and ostrovok.ru give the hotels for the dates in the start address; kompra.kz-bin finds Kazakhstan companies by BIN; zoon.ru takes everything from the list pages and needs its pauses; 11880.com is set to "Мой Chrome", the site refuses a plain browser; not tested yet that way |
| content-parsers | articles-parser, content-by-urls, forum-parser, wikipedia.org; from 8.0.47: kinopoisk.ru, play.google.com, wordpress-blog, blog-moz.com; from 8.0.49: statji-po-zaprosam, youtube.com-poisk-video; from 8.0.50: instagram.com-po-heshtegu; from 8.0.53: imdb.com-top-250, imdb.com-poisk | statji-po-zaprosam takes search words, finds pages through Yandex and saves the article text; youtube.com-poisk-video takes search words, up to 300 videos for each, no yt-dlp needed; instagram.com-po-heshtegu collects posts by a hashtag (author, date, text, likes, comments), the user must be signed in to Instagram in that Chrome; imdb.com-poisk takes the address of an IMDb search; wordpress-blog reads the feed of any WordPress blog (address + `/feed/`); forum-parser is made for XenForo forums (start: mmgp.com) |
| news-parsers | interfax.ru | before 8.0.40 it was newsru.com, a site without news since 2021 |
| seo-parsers | title-keywords-description-h1-h2-h3, whois, google-search, yandex-search (from 8.0.47); from 8.0.49: wordstat.yandex.ru, yandex-reklama | wordstat.yandex.ru takes search words and gives up to 200 phrases with monthly shows, the user must be signed in to Yandex in that Chrome; yandex-reklama collects the ads of Yandex search; whois takes domains, one per line; google-search is set to "Мой Chrome", a robot check is answered by the user |
| tender-parsers | zakup.sk.kz, eep.mitwork.kz, ets-tender.kz (from 8.0.46), rostender.info (from 8.0.49, Russia, the customer's name is hidden without sign-in) | tender portals: subject, sum, dates; the start pages have a page range such as `page={1,5}`, change its numbers for more pages |
| shop-parsers | allegro.pl-katalog (from 8.0.46), kaspi.kz (from 8.0.45), rozetka.com.ua, amazon.com-tovar, ebay.com, etsy.com; from 8.0.47: ozon.ru, wildberries.ru, wildberries-artikuly, market.yandex.ru, mvideo.ru, 21vek.by, catalog.onliner.by, e-1.ru; from 8.0.48: citilink.ru; from 8.0.53: amazon.de, ebay.de, geizhals.at (Austrian price comparison), knjizare-vulkan.rs (Serbian books) | wildberries-artikuly takes article numbers, one per line; ebay.com and ebay.de work through the extension (ebay.com from 8.0.52); etsy is set to "Мой Chrome", the site refuses a plain browser; not tested yet that way; citilink.ru is set to "Мой Chrome" too and works |

Set to "Мой Chrome через расширение", the extension must be connected: ozon.ru, wildberries.ru, wildberries-artikuly, market.yandex.ru, cian.ru, realty.yandex.ru, yandex-search, yp.ru, robota.ua, mobile.de, avito.ru, statji-po-zaprosam, wordstat.yandex.ru, yandex-reklama, rostender.info, ebay.com, ebay.de, immowelt.de, instagram.com-po-heshtegu.

herold.at is an Austrian and golocal.de a German directory. From 8.0.40 the program updates the samples the user has not changed and adds new ones; a changed sample stays as it is. From 8.0.52 repaired and new samples also come without a new version of the program: the window "Обновились готовые кампании", the same line at the bottom of the main window, or "Программа" -> "Проверить обновления". If the user changed only the start pages, the export, the threads or the limit of results, the sample is updated and these stay; if they changed anything else (fields, XPath), it is not touched. The file before the update is in `%APPDATA%\Datacol8\Samples\before`. VK, AliExpress and Taobao samples are not shipped; for AliExpress and Taobao there is the kind "Данные через сервис".

avito.ru-nedvizhimost, allegro.pl-katalog and yandex-directory-contacts work in the user's ordinary Chrome: the extension is connected once ("Подключить расширение" in the main settings) and Chrome must be open. avito, allegro, otomoto and kaspi take the rows from the list and do not open the ads or products; avito and otomoto do not collect phones.

## Kinds: input and settings

Common to all kinds except the parser: `ExportExcel`, `ExcelFolder`, `ExportTelegram`, `ExportGoogleSheets`, `ExportGoogleDocs`, and the same `des/...` settings as in the parser for the own format, FTP, MySQL and WordPress. `ResultsLimit` stops after so many rows where the kind has it.

Every kind has its own file with its own root element. Create them in the program or with the MCP tool `create_campaign`, not by hand. Exact paths and values of all settings: `get_campaign`.

| Kind (id) | File | Input, one per line | Main settings | Needs |
|---|---|---|---|---|
| Парсер сайтов (`parser`) | `.dc8` | start pages | fields, links to follow, browser, export | for sites that build pages with JavaScript: the browser |
| Организации из Google Maps (`google-maps`) | `.gmaps` | search queries: кафе, стоматология | `Center` (from 8.0.40 also a city name: `Минск, Беларусь`), `RadiusKm`, `CellKm`, `Language`, pause | Edge or Chrome |
| Организации из Яндекс Карт (`yandex-maps`) | `.ymaps` | search queries | `Center`, `RadiusKm`, `CellKm`, pause (15-30 seconds by default, do not shorten it) | Edge or Chrome |
| Отзывы Google Maps (`google-reviews`, from 8.0.44) | `.greviews` | links to places, or search words: стоматология Казань | `Browser`, `SignedIn`, `ReviewsLimit` (0 = all), `PlacesLimit` (places taken for a line of words), `Authors`, pauses | without a Google sign-in Google gives only 5 reviews per place |
| Мониторинг цен (`price-monitor`) | `.pmc` | a table from Excel: product, our price or our link, then links of competitors | `MatrixFile`, `Rules` (price XPath for a site), `PriceLists` (supplier files), `SuggestPrice`, `BelowPercent`, `MinMarkup`, `Rounding`, `SkipOutOfStock`, `TrackChanges`, `KeepDates` | - |
| Данные через сервис (`data-services`, from 8.0.51) | `.dataservice` | search words, links or product numbers, depends on the site (below) | `Site` (what to collect), `PerInput` (rows per line, 50 by default), `MaxDollars` (Apify only, dollars per line, 1 by default), own actor: `Actor`, `ActorInput`, `ActorFields` | the user's own key of TMAPI or Apify: "Программа" -> "Ключи AI..."; the service is paid |
| Цены поставщиков для JTL-Wawi (`supplier-prices`) | `.spc` | none, two files in the settings | `PriceFile`, `ArticleFile`, `Discount1`, `UpdateSales` | an article export from JTL |
| Данные из текста (`ai-text`) | `.ait` | texts, or a table from Excel, or the results of the previous campaign | `Fields` ("Цена: число", one per line), `Several`, `TextsFile`, `TextColumns`, `Pictures`, `PictureColumn` (from 8.0.42), `Provider`, `Model`, `RowsLimit` | the user's own key of an AI service: "Программа" -> "Ключи AI..." |
| Сообщения Telegram (`telegram-messages`) | `.tgc` | channels and groups | `Days` or `DateFrom`/`DateTo`, `Keywords`, `ExcludeWords`, `OnlyNew`, `Comments`, `DownloadMedia`, `AuthorsReport` (who wrote and how many messages) | own Telegram account, api_id and api_hash |
| Поиск каналов и групп Telegram (`telegram-search`, from 8.0.44) | `.tgs` | search words, one request per line | `What` (channels, groups or both), `MinMembers`, `Descriptions`, pauses | the same |
| Участники Telegram (`telegram-members`) | `.tgm` | groups | `FromMessages`, `Unique`, `SkipBots` | the same |
| Подписчики Instagram (`instagram-followers`) | `.igf` | profiles | `FollowersLimit`, `Contacts`, pauses | own Instagram accounts, signed in through the browser window |
| Субтитры YouTube (`youtube-subtitles`) | `.yts` | videos, playlists, channels | `Languages`, `AutoSubtitles`, `ByPhrases` | the yt-dlp program |
| Видео и каналы YouTube (`youtube-videos`, from 8.0.44) | `.ytv` | videos, playlists, channels or search words | `VideosLimit`, `ChannelsReport` (channels in a file of their own), `Pause` | the yt-dlp program |
| Комментарии YouTube (`youtube-comments`, from 8.0.44) | `.ytc` | the same | `VideosLimit`, `CommentsLimit`, `RepliesLimit` (0 = no replies), `Order` (`top`, `new`), `Authors` | the yt-dlp program |
| Публикация постов (`social-posts`) | `.psc` | posts, or a table with the columns "Текст" and "Картинка", or the results of the previous campaign | `Template` (`%Название%`), `PictureWords` (from 8.0.43), `Telegram` + `TelegramChannel`, `WordPress` + `WordPressSite` and others, `Facebook`, `Instagram`, `ShowFirst`, `MaxPosts`, pause in minutes | Telegram: the bot of the program as an admin of the channel; WordPress: an application password; Facebook and Instagram: sign-in in Chrome |
| Публикация видео на YouTube (`youtube-upload`) | `.ytu` | video files or a folder; after `|` title, description, tags, time | `ClientFile`, `Privacy` (`private` by default), `Tags`, `Category`, `Again` | the user's own Google access file (JSON), steps: https://www.web-data-extractor.net/help/publikaciya-na-youtube |
| Проверка индексации (`index-check`) | `.ixc` | pages or a sitemap address | `Google`, `Yandex`, `Limit`, `PauseFrom`, `PauseTo` | Google Chrome |
| Проверка прокси (`proxy-check`) | `.pxc` | proxies: `host:port` or `host:port:login:password` | `FromSet`, `Type`, `Site`, `SaveTo` | - |

Good to know:
- **Maps:** columns are the name, category, address, phone, site, rating, number of reviews, opening hours, coordinates and link; Yandex Maps also gives social networks. Texts of reviews are collected by "Отзывы Google Maps"; e-mails are not collected (for them: a chain with `email-parser`). From 8.0.45 new maps campaigns have `Browser` = `extension`: they work in the user's ordinary Chrome through the Datacol extension, so the sites limit them less. Until the extension is connected, the run goes in the browser of the program and says how to connect it. An empty `Browser` is the browser of the program.
- **Data through a service:** values of `Site` and what goes into the input:
  - TMAPI: `1688-search` (words in Chinese), `aliexpress-search` (words), `1688-items`, `taobao-items` (also Tmall), `aliexpress-items` (links or numbers of products; variants, characteristics, photos and the seller).
  - Apify: `apify-prom` (words), `apify-vseinstrumenti` (words, a link to a section or a product), `apify-technodom` (a link to a section or a product), `apify-otto` (words or a link), `apify-kolesa` (a link to a search), `apify-11880` (what and the city after a comma: `Rechtsanwalt, Berlin`).
  - `apify-own`: any other actor of apify.com/store. `Actor` = its page or `author/name`, `ActorInput` = its input in JSON with `{запрос}` where the line goes, `ActorFields` = one field per line, each becomes a column; empty = the whole record in one column and the list of fields in the log.
  - Every row costs the user money at the service. Before a trial set `PerInput` to 10 and ask the user; `result_limit` alone does not lower what an Apify actor collects. Do not name prices of the services.
- **Telegram:** a closed group or channel works only if the user's account is already in it; the input is then its invite link or a link to any message there. Members are visible only when the group shows them.
- **Index check:** opens Google Chrome with a separate Datacol profile. If the search engine asks to confirm that the user is not a robot, the user answers in the window within 5 minutes and the check goes on. "Не проверено" means the search engine did not answer, it does not mean "not in the index".
- **Data from text:** the texts are sent to the AI service the user chose, and the service charges for it. Suggest `RowsLimit` 5-10 for the first try. Texts that were already read are not sent again.
- **Proxy check:** "Сохранить рабочие в набор" stores the working proxies as a set that any campaign can choose.
- **Publishing posts:** `ShowFirst` is on by default: the program shows each post and asks. Leave it on, and never answer that question yourself: ask the user about every post. A post is not published twice. Facebook and Instagram do not allow automatic actions and may restrict the account: few posts, long pauses. WordPress posts are drafts by default (`WordPressDraft`).
- Accounts, keys, proxies with passwords and codes are entered by the user in the program. Never ask for them in chat.
