# Datacol 8 on a Mac, on Linux and on a server

State: 29 December 2026. All are test versions. They are not on the download page: the user asks support for them (https://t.me/datacol_support). Datacol 7 has none of them.

## Mac

The same program with windows: campaign tree, wizard, settings, runs, schedule, Picker, updates. The same `.dc8` files. Two builds: Apple M1 and newer, and Intel.

- First start: macOS warns about an unknown developer. macOS 14 and older: right click on the program, "Открыть", "Открыть" again. macOS 15 and newer: "Системные настройки" -> "Конфиденциальность и безопасность" -> "Все равно открыть".
- The Picker works in a separate Chrome window, so Google Chrome or Edge must be installed.
- No icon near the clock: the window is minimised to the Dock.
- VPN: do not promise it on a Mac, it was not checked there.

## Linux with windows

The same program as on a Mac, for 64-bit Linux on Intel or AMD with a desktop and Google Chrome (checked on Ubuntu).

- Install: `curl -fsSL https://updates.web-data-extractor.net/datacol8/linux/install.sh | sh`. No administrator password; the program appears in the menu of programs, its folder is `~/.local/opt/datacol8`, results are in `~/Datacol`.
- The Picker works in a separate Chrome window. There is no icon near the clock.

## Server (Linux or Mac, no window)

A console program `datacol8`. The campaign is made on a computer with the window, its file is copied to the server and started by a command, usually from cron. There is no Picker and no creation of campaigns there.

| Command | What it does |
|---|---|
| `./datacol8 login` | Sign-in. It prints an address: the user opens it on their own computer, signs in, then copies the whole address `http://127.0.0.1...` of the page that does not open and pastes it into the console |
| `./datacol8 license` | Shows the license |
| `./datacol8 run shop.dc8 --results 10 --quiet` | Runs a campaign, here with a limit for a trial |
| `./datacol8 key openai` | Stores a key of an AI service (also `anthropic`, `deepseek`, `gemini`, from 8.0.43 `pexels` for photos of posts, from 8.0.51 `tmapi` and `apify` for "Данные через сервис"); the user pastes it when asked |

- Every day at 6:00: `crontab -e`, line `0 6 * * * $HOME/datacol8/datacol8 run $HOME/campaigns/shop.dc8 --quiet`.
- Results and logs are in `~/Datacol`. Folders such as `D:\...` from the settings do not exist there, those files go to `~/Datacol` too.
- Chains work: keep the files of the chain in the same subfolders.
- A server counts as one more computer: while it works, the program on the other computer is signed out.
- "Couldn't find a valid ICU package": `sudo apt install -y libicu-dev`.
- Browser campaigns need Google Chrome on the server and run hidden. "Мой Chrome" and the extension do not work there: add `--engine playwright`.
- Not available on a server: Google sign-in (Sheets, Docs, uploading to YouTube), shared proxy sets and notices of the program window, VPN programs of Windows. Proxies written in the campaign itself work.
- "Сообщения через формы сайтов" is not for a server: it opens Chrome with a window, and a person sends the forms.
- "Тексты нейросетью" (from 8.0.63) work there with the same AI key. "Файл с источниками" and a file with start URLs need a path on the server: a path such as `D:\...` is not found.
- "Сравнение прайсов поставщиков" works there too, no browser needed: put the price list and the export of the shop on the server and give their paths there. The Excel file, the import file and the history of the price lists (from 8.0.68) go to `~/Datacol`.
- Telegram campaigns ask for the login code in the console, so the first run is made by hand.
