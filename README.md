<p align="center">
  <img src="docs/images/logo.png" width="110" alt="BooruBrowser logo">
</p>

<h1 align="center">BooruBrowser</h1>

<p align="center">
  <b>Browse and search your BooruFetcher downloads like a booru site - right on your own PC.</b><br>
  Free &bull; Windows 10 / 11 &bull; nothing to install
</p>

<p align="center">
  <a href="https://github.com/badraccoon404/BooruBrowser/releases/latest"><img src="https://img.shields.io/github/v/release/badraccoon404/BooruBrowser?label=download&color=ff5f8f" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-8a6bff" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/price-free-4fd08a" alt="Free">
  <a href="https://throne.com/badraccoon404"><img src="https://img.shields.io/badge/support-Throne-ff5f8f" alt="Support on Throne"></a>
</p>

> [!WARNING]
> **18+ only.** BooruBrowser shows files from your own folders, which can include sexually explicit content. It is meant for adults only. Only use it where viewing adult content is legal. You are responsible for what you view and share - see the full [disclaimer](#disclaimer).

<p align="center">
  <img src="docs/images/browse-dark.png" width="820" alt="BooruBrowser - browsing a library">
</p>

---

## Contents

- [What it does](#what-it-does)
- [Download and install](#download-and-install)
- [Getting started](#getting-started)
- [Searching](#searching)
- [Favorites, folders and deleting](#favorites-folders-and-deleting)
- [Phone and other devices](#phone-and-other-devices)
- [Addons and Goon Controller](#addons-and-goon-controller)
- [Where your data lives](#where-your-data-lives)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)
- [Privacy and safety](#privacy-and-safety)
- [Support the project](#support-the-project)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## What it does

- **Your collection, like a booru site** - a fast thumbnail grid of everything BooruFetcher downloaded, with pages or endless scroll.
- **Search by tags** - include, exclude, "any of", wildcards, tag types, ratings, file types and sites, with **suggestions as you type**.
- **Tags coloured and grouped by type** (artist, character, copyright, general, meta, ...) - straight from BooruFetcher's tag data.
- **Rating and site toggles** - show or hide explicit / questionable / safe / general, and each site, with one click.
- **Favorites and your own folders** - a picture can be in any number of folders. Nothing is copied or moved on disk.
- **Your own non-booru files** - add any folder of pictures and videos; sub-folder names become searchable tags.
- **Delete files you don't want** - to the Recycle Bin, PC only, with a confirm button you have to click with the mouse.
- **Use it on your phone or tablet** over your own home Wi-Fi - with a password, HTTPS encryption and a QR code to connect.
- **Runs quietly in the system tray**, so the window opens instantly.
- **Addons** - switch on extra features such as **Goon Controller** (timed sessions with popups, slideshows, narrators).
- **One-click updates**, a **quickstart guide**, a built-in **help and troubleshooting** page and a **dark / light theme**.

<p align="center">
  <img src="docs/images/browse-light.png" width="49%" alt="Light theme">
  <img src="docs/images/viewer.png" width="49%" alt="Viewer with tags">
</p>

---

## Download and install

**You need:** Windows 10 or 11. That's it - BooruBrowser runs on PowerShell and Microsoft Edge, which are already part of Windows. To have something to browse, you'll want [**BooruFetcher**](https://github.com/badraccoon404/BooruFetcher) too.

1. Go to the [**latest release**](https://github.com/badraccoon404/BooruBrowser/releases/latest) and download **`BooruBrowser vX.X.zip`** (under *Assets*).
2. **Unblock the zip** (recommended): right-click the zip &rarr; **Properties** &rarr; tick **Unblock** at the bottom &rarr; **OK**.
   *This stops Windows from showing a security warning every time you start the program.*
3. **Extract** the zip into a folder of your choice, for example `C:\Users\<you>\BooruBrowser` or `D:\Programs\BooruBrowser`.
   *Don't run it from inside the zip, and avoid `C:\Program Files` (BooruBrowser needs to be able to update its own files and keep its `data` folder).*
4. Double-click **`BooruBrowser.vbs`**. The very first start takes a few seconds while BooruBrowser prepares itself.
5. **Create a password** (it protects your library, also on this PC - tick *Remember this device* so you don't have to type it every time).
6. Confirm that you are 18 or older. The **quickstart guide** then walks you through the rest - you can open it again any time with the **?** button.

<p align="center">
  <img src="docs/images/help.png" width="700" alt="Quickstart guide">
</p>

<details>
<summary><b>Windows says "Windows protected your PC" or shows a security warning</b></summary>

This happens with programs downloaded from the internet that aren't from a big company. Unblocking the zip (step 2) prevents it. Otherwise click **More info &rarr; Run anyway** (or **Open**). BooruBrowser is plain, readable code - you can open `BooruBrowser.ps1`, `engine\BooruEngine.cs` and the files in `web\` in Notepad and read every line.
</details>

<details>
<summary><b>Why is there a .bat file as well?</b></summary>

`BooruBrowser (debug).bat` starts the same program, but keeps a console window open. Use it only if BooruBrowser doesn't start - the console then shows the error.
</details>

<details>
<summary><b>I closed the window - is it still running?</b></summary>

Yes. BooruBrowser keeps running in the system tray (by the clock, maybe behind the **^** arrow) so it opens instantly next time. Click the icon to open the window again, or right-click it &rarr; **Exit BooruBrowser** to close it completely.
</details>

---

## Getting started

1. **Choose your downloads** - *Settings &rarr; Library &rarr; Browse...* and pick BooruFetcher's **main** downloads folder (the one that holds your collection folders), then **Save folders**. Everything inside is found automatically.
2. **Browse** - scroll the grid, click a picture to open it. <kbd>&larr;</kbd> <kbd>&rarr;</kbd> go to the previous / next one, <kbd>F</kbd> makes it a favorite, <kbd>Esc</kbd> closes it.
3. **Filter** - the **G S Q E** buttons show or hide ratings, the **Sites** list in the sidebar shows or hides sites.
4. **Organise** - press **&hearts;** to favorite, and make your own folders with **+** in the sidebar.
5. **Make it yours** - *Settings &rarr; Display* for light mode, pages or endless scroll, posts per page and thumbnail cropping.

Tip: optional - add folders with **your own pictures and videos** under *Settings &rarr; Library &rarr; Your own files*. They show up as **Local files**.

---

## Searching

Type tags in the search box at the top - suggestions appear as you type, coloured by type.

| Type this | To get |
|---|---|
| `red_hair smile` | posts with both tags |
| `-smile` | leave out posts with this tag |
| `~cat_ears ~fox_ears` | posts with at least one of these |
| `*_eyes` | wildcard: any tag ending in "_eyes" |
| `artist:name` | a tag of that type (also `character:`, `copyright:`, `circle:`, `species:`, `meta:`) |
| `rating:e` | `e` explicit, `q` questionable, `s` safe, `g` general - several: `rating:q,e` |
| `type:video` | `video`, `gif`, `image` or `animated` |
| `site:danbooru` | only that site - several: `site:rule34,e621` - `-site:e621` leaves one out - `site:local` = your own files |
| `fav:yes` | only favorites (`fav:no` for the rest) |
| `infolder:no` | posts not sorted into any folder yet |
| `order:random` | also `added`, `added_asc`, `id`, `id_asc` |

**Supported sites:** everything BooruFetcher downloads - Danbooru, e621, Gelbooru, Rule34, Hypnohub, Safebooru, Censoredbooru, Realbooru, yande.re and Konachan - each with its own badge. Files from other sites are recognised too, as long as they're named like `site_12345.jpg`.

> BooruBrowser is not affiliated with any of these sites.

---

## Favorites, folders and deleting

- **Favorites** - press **&hearts;** in the viewer or on a selection, or <kbd>F</kbd>.
- **Folders** - make them with **+** in the sidebar. Drag pictures onto a folder, or select them and use **Add to folder**. A picture can be in many folders; removing it from a folder never deletes the file.
- **Select several** - <kbd>Ctrl</kbd>+click, <kbd>Shift</kbd>+click, <kbd>Ctrl</kbd>+<kbd>A</kbd>, or press and hold on a phone.
- **Delete** (PC only) - select, then the small bin at the far right of the selection bar. Files go to the **Recycle Bin**. The confirm button only reacts to a real mouse click - <kbd>Enter</kbd> and every other key cancel - so you can't delete anything by accident.

BooruBrowser never changes BooruFetcher's own files. Favorites and folders are kept separately in BooruBrowser's `data` folder.

---

## Phone and other devices

Use your library on your phone or tablet, over your **own home Wi-Fi**:

1. On the PC: *Settings &rarr; Phone & devices* &rarr; switch on **Allow phones and other devices** and read the warning.
2. Windows asks for permission once (to let devices on your **private** network connect) - press **Yes**.
3. Scan the **QR code** with your phone, or type the address it shows.
4. Your phone shows a certificate warning the first time - tap **Advanced &rarr; Continue**, or install BooruBrowser's certificate once to get rid of it (the steps are in the same settings page; it's done in the phone's own **Settings app**).
5. Sign in with your password.

- The connection is **encrypted (HTTPS)** by default and every device needs the password.
- It only works inside your home network - BooruBrowser is never reachable from the internet.
- Deleting files, choosing folders, phone access and addons can only be changed **on the PC**.

> [!IMPORTANT]
> Only use phone access on your own private home network, never on public or shared Wi-Fi. Anyone you give your password to can see your library.

<details>
<summary><b>Too much trouble with the certificate warning?</b></summary>

Untick **Encrypt the connection (HTTPS)** in *Settings &rarr; Phone & devices* on the PC and scan the new QR code. Phones then connect with plain `http://` - no warnings and nothing to install. **But** your password and pictures then travel **unencrypted** over your Wi-Fi, so anyone else on the same network could see them. Only do this on your own private home network that you trust.
</details>

<details>
<summary><b>Using a VPN?</b></summary>

A VPN on the PC can hide it from your phone. Switch on the VPN's **Allow LAN** / **Local network sharing** option, or turn the VPN off. If the PC has several addresses, choose another one in *Settings &rarr; Phone & devices* and scan the new QR code.
</details>

<p align="center">
  <img src="docs/images/mobile.png" width="260" alt="BooruBrowser on a phone">
</p>

---

## Addons and Goon Controller

Addons add extra features without cluttering the plain browser. Switch them on in *Settings &rarr; Addons*. With one addon on, its button sits in the top bar; with several, they're grouped under **&#8943;**.

**Goon Controller** (included) runs timed sessions with content from a folder, tags or sites:

- **Session types** - popups all over the screen, a full-screen slideshow (automatic or manual), or one chosen video.
- **Modes** - Calm, Normal, Spicy, Intense or Custom, and a timer (1 - 20 minutes, custom, or *until a time*).
- **Narrators** - your own audio, start and goodbye sequences, timed clips (`30sec_...`, `2min_...`), text popups.
- **Locked mode** for the final stretch, background blur, video ducking while the narrator talks, and **light mode** for phones and slower PCs.
- **Panic** - <kbd>Esc</kbd> ends everything at once, always.

<p align="center">
  <img src="docs/images/goon-controller.png" width="700" alt="Goon Controller session window">
</p>

> [!NOTE]
> After every **completed** session (the timer reaches zero and the goodbye has finished), Goon Controller opens my support page on Throne in your browser. It never opens when you end a session early or use panic. You can switch this off at the bottom of the session window, under *Session*.

Narrator files go in `data\addons\goon-controller\Narrators\<narrator name>\` - the **Open Narrators folder** button takes you there. The full guide is in *Settings &rarr; Goon Controller*.

---

## Where your data lives

```
BooruBrowser\
+-- BooruBrowser.vbs              <- start BooruBrowser
+-- BooruBrowser (debug).bat      <- the same, with a console window for errors
+-- engine\  web\  addons\        <- the program itself (replaced by updates)
+-- data\                         <- YOUR data - never touched by updates
    +-- library.json              <- favorites and folders
    +-- settings.json             <- library folders and settings
    +-- auth.json                 <- your password (stored scrambled, never as plain text)
    +-- thumbs\  previews\        <- thumbnails (made automatically, safe to delete)
    +-- addons\                   <- addon settings and your narrator files
    +-- log.txt                   <- what happened (useful when something goes wrong)
```

- **Back up** your favorites and folders by copying the `data` folder.
- **Forgot your password?** Exit BooruBrowser (tray icon &rarr; **Exit**), delete `data\auth.json` and start again - you'll be asked for a new one. Favorites and folders are kept.

---

## Updating

BooruBrowser checks for updates every time it starts. The button at the bottom of the sidebar shows **Up to date** - or **Update to vX.X** when a new version is out. Click it and BooruBrowser downloads the update, replaces its program files and restarts. The window reloads by itself.

**Your favorites, folders, settings, password and narrators are always kept.**

<p align="center">
  <img src="docs/images/update.png" width="260" alt="Update button">
</p>

You can also update by hand: download the newest zip from [Releases](https://github.com/badraccoon404/BooruBrowser/releases) and extract it over your old folder (keep the `data` folder). Starting the new version closes an older one that is still running in the tray.

---

## Troubleshooting

The **?** button in BooruBrowser has a full troubleshooting guide. The most common problems:

| Problem | Fix |
|---|---|
| **Nothing opens** | Look for the icon in the tray (behind the **^** arrow by the clock). Otherwise start `BooruBrowser (debug).bat` to see the error, and check `data\log.txt`. |
| **"Could not start: no port could be opened"** | Some VPNs, WSL, Docker or Hyper-V reserve network ports. BooruBrowser already tries many ports by itself - restart the PC and try again. |
| **The library is empty** | *Settings &rarr; Library* marks a moved or renamed folder with **&#9888; folder not found**. Remove it, add the new location and press **Save folders**. |
| **New downloads don't show up** | Press **New downloads found &middot; Refresh** at the bottom of the sidebar, or **Rescan library** in *Settings &rarr; Library*. |
| **Browse... doesn't seem to open anything** | The folder window may be behind BooruBrowser - look for it on the taskbar. Or paste the folder path into the box next to Browse and press **Add**. |
| **The phone can't connect** | Same Wi-Fi (not a guest network), VPN off or *Allow LAN* on, the Windows network set to **Private**. Routers with *AP / client isolation* block it too. |
| **It worked, but now the phone can't connect** | The PC got a new address from the router, or you switched encryption on/off (`https://` &harr; `http://`) - scan the QR code again. |
| **The phone says "Your connection is not private"** | Expected the first time: tap **Advanced &rarr; Continue**, install the certificate (in the phone's own Settings app), or untick **Encrypt the connection** on the PC - see [Phone and other devices](#phone-and-other-devices). |
| **A video doesn't play** | Browsers play MP4, WebM and most MOV files. MKV / AVI / WMV usually don't - use *Show file in Explorer*. H.265 needs the *HEVC Video Extensions* from the Microsoft Store. |
| **Some video thumbnails stay empty** | Put `ffmpeg.exe` (from [ffmpeg.org](https://ffmpeg.org)) in the BooruBrowser folder and restart. |
| **"Update check failed"** | Check that the PC is online and click the button to try again, or update by hand from [Releases](https://github.com/badraccoon404/BooruBrowser/releases). |
| **A Goon Controller session stops or the window goes blank** | Tick **Light mode** in the session window, use a calmer mode, and leave out huge GIFs and 4K videos. |

Still stuck? [Open an issue](https://github.com/badraccoon404/BooruBrowser/issues) and include the last lines of `data\log.txt` (**remove folder names you'd rather keep private first**).

---

## Privacy and safety

- **No tracking, no ads, no accounts with me.** BooruBrowser only connects to GitHub to check for updates. Your library never leaves your PC.
- **Everything stays on your PC** - your files, favorites, folders, settings and logs.
- **Password protected** - also on the PC itself. The password is stored scrambled (PBKDF2), never as plain text, and too many wrong tries lock that device out for a while.
- **Phone access is off by default** - when you switch it on, it only works on your private home network, with your password, and encrypted unless you choose otherwise.
- **Your files are safe** - BooruBrowser never changes BooruFetcher's files, and deleting only ever moves files to the Recycle Bin, from the PC itself.
- **Open and readable** - all of BooruBrowser is plain code you can read in Notepad.

---

## Support the project

BooruBrowser is **completely free**. I make these programs in my free time, and they take quite some effort. If you enjoy BooruBrowser and want to see more programs and future updates, any support is very welcome and truly appreciated.

<p align="center">
  <a href="https://throne.com/badraccoon404"><img src="https://img.shields.io/badge/%E2%99%A5%20Support%20me%20on-Throne-ff5f8f?style=for-the-badge" alt="Support me on Throne"></a>
</p>

You can also find the **&hearts; Support** button in the top-right corner of BooruBrowser.

---

## Disclaimer

BooruBrowser is a free tool that shows files that are already on your computer. Badraccoon404, the maker of BooruBrowser, does not host, own, upload, control or review any of that content, and is not responsible for what users keep, view or share. **You alone are responsible** for how you use BooruBrowser, for the content you view with it, and for following the laws of your country.

BooruBrowser is meant for **adults (18+) only**. By using it you confirm that you are a legal adult and that viewing adult content is legal where you live.

BooruBrowser is provided **"as is", without any warranty** of any kind. To the extent the law allows, Badraccoon404 is not liable for any damage, data loss or legal consequence resulting from its use.

BooruBrowser is not affiliated with, endorsed by or connected to any of the websites its files may come from. All names and trademarks belong to their owners.

---

## License

Copyright &copy; 2026 Badraccoon404. BooruBrowser is free to download and use - see [LICENSE](LICENSE) for the details.

<p align="center">Made with ♥ by <b>Badraccoon404</b> &bull; Happy browsing!</p>
