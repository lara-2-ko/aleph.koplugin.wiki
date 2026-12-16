# Calibre-Web in the Library

*New in 1.4.0.* Aleph can show your own **Calibre-Web** (or Calibre's content server) next to the books on your e-reader, and download from it.

![Calibre-Web in the Library](https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/calibre-web-library.png)

## Set it up

1. In Aleph, open **Settings → Library → Calibre-Web / BookOrbit**.
2. Under **Calibre-Web or Calibre**, fill in:
   - **Server address**: the address you open Calibre-Web at in a browser, with its port, for example `http://192.168.1.20:8083`. Use `http://` unless your server really uses `https://`. Calibre-Web's usual port is **8083**; Calibre's content server usually uses **8080**.
   - **Username** and **Password**: your Calibre-Web login. The password is kept as typed in KOReader's settings file on the e-reader.
   - **Download folder**: where new books are saved. Choose a folder Aleph's library already scans (Settings → Library → Library folders), so downloaded books show up straight away.
3. With an `https://` address, **Check the server's certificate** is on. Leave it on. Turn it off only if your own server uses a certificate it made itself, and only on a network you trust.
4. In the Library, open **Sort and filter**. The top switch now has **This device** and **Calibre-Web**. You can also reach it from **Go to → Calibre-Web** in Aleph's menu, or with the **Calibre-Web** widget (Customize Home → Add widget → Library).

Until a server is set, none of these appear. Aleph asks the server for nothing until you open Calibre-Web, and only while Wi-Fi is on.

![Settings, Library, Calibre-Web](https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/settings-library-calibre-web.png)

## Browse

Calibre-Web's books look like yours: covers in the grid or rows in the list. Sort by title, author, series, added, read or progress; filter by reading status, genre (Calibre's tags), format, and with the extra filters language, pages and release year. Search looks through them too.

![Sort and filter with Calibre-Web chosen](https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/calibre-web-sort-filter.png)

**On this device** (in the sheet) shows all books, only those you have, only those you don't, or only those with an update.

![On this device filter](https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/calibre-web-on-this-device.png)

The first time, the whole catalogue is read in the background (a moment for a large library) and kept on the device, so afterwards the books show at once. Aleph checks for new books at most every ten minutes and fetches only those. **Check Calibre-Web now** reads everything again, and so does a weekly refresh. Offline, the books read last time still show, those not on the device greyed.

## A book's page

![A Calibre-Web book page](https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/calibre-web-book-page.png)

The page is laid out like Aleph's own: cover, series, title, authors, Calibre's rating, the year (or the date it was added), the description, genres, and the shelves **Similar books** and **More by** the author. **Download** saves the book (EPUB first, or another format) and the Library picks it up. A book you already have shows **Read** or **Resume**. If Calibre changed it after it reached the device, the page says so and **Update** replaces the file, keeping your place, highlights and notes.

## Download several at once

Hold a book, tap more, then **… → Download**; or choose **Choose books to download** in Sort and filter. Up to 50 are downloaded one after another, and a tap on "Downloading…" stops.

![Download several books](https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/multi-select-actions.png)

**Update all** in the sheet updates every book Calibre changed, one after another, keeping places, highlights and notes.

## Tools for problems

Both are in KOReader's **Tools → More tools**:

- **Find duplicate books** lists books you have more than once (also copies with the same Calibre or Goodreads id) and lets you move the extra copies to the trash. You choose which copy to keep.
- **Fix wrongly updated books** finds files that hold a different book than their name says, and offers to download the right file from Calibre-Web over each. Open Calibre-Web in the Library once before running it, so Aleph has the catalogue.

## With two e-readers

With [Aleph sync](Sync-Two-E-Readers) on, a book you are reading on the other e-reader shows in **Continue reading** even when it isn't on this one; tap it to open its Calibre-Web page and download it.

## Safety

Aleph will not overwrite a book on your device with a different one: a download replaces a file only when it is the same book (same Calibre ID, or the same title and the same authors). If you see "Already on this device", the book was found by title and author.

## If something goes wrong

| Message | What to do |
|---|---|
| Turn on Wi-Fi to browse Calibre-Web | Aleph only asks the server while Wi-Fi is already on. |
| Calibre-Web could not be reached | Check the address and port, and that the server is running and on the same network. |
| The connection was dropped | The address may start with `https://` while the server uses `http://`, or the port is wrong (Calibre-Web: 8083). |
| Calibre-Web did not accept the username or password | Check them in Settings → Library → Calibre-Web. |
| No catalogue was found at this address | The address is not a Calibre-Web or Calibre content server. |
| The server's certificate was not accepted | Check the date on the e-reader. For a server with a certificate of its own, see **Check the server's certificate** above. |
| Not enough memory free to read Calibre-Web now | Close the book or restart KOReader, then try again. |

If a problem stays, open an [issue](https://github.com/lara-2-ko/aleph.koplugin/issues) with your `crash.log` (see [Troubleshooting](Troubleshooting)); Aleph's lines start with "Aleph:".

## BookOrbit as the library (experimental)

Set **Server** to **BookOrbit** and enter an OPDS username and password made in BookOrbit (the address alone gets `/api/v1/opds`). You can browse, search, see covers and download. Reading progress is synced separately, with a different account: see [BookOrbit sync](BookOrbit-Sync). There is no **Update**, and audiobooks are not listed. **This has not yet been tried against a real BookOrbit server**, so please report what you find.

The password is kept as typed in KOReader's settings.
