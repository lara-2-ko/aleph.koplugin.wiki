# WebDAV sync and library

New in 1.5.0. Aleph can use a **WebDAV server** in two ways, together or apart:

- **Sync**: Aleph's own sync between e-readers (positions, highlights, notes, bookmarks, status and stars, reading goals and statistics) through a folder on the server, instead of Dropbox.
- **Library**: the books in a folder on the server show in the Library, next to This device and Calibre-Web. Tap one to download it and open it.

WebDAV is offered by many services and home servers: Koofr, Nextcloud, ownCloud, pCloud, Synology and other NAS boxes, and others.

## What you need

- The server's **WebDAV address**. For Nextcloud it ends in `/remote.php/dav/files/your-user-name`; for Koofr it is `https://app.koofr.net/dav/Koofr`. Your service's help pages give it.
- Your **user name** and **password**. If the service offers **app passwords** (Nextcloud, Koofr and others do), make one for Aleph and use it instead of your main password.
- Wi-Fi on the e-reader.

## Sync through WebDAV

1. On the e-reader: **Tools → Aleph sync (Dropbox, WebDAV) → Connect WebDAV**.
2. Type the **address**, the **user name**, the **password** and the **folder on the server** (for example `/Aleph sync`). Tap **Connect**.
3. Aleph checks the server. If the folder is not there yet, Aleph makes it.
4. Do the same on your other e-reader, **with the same folder**.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/aleph-sync-menu.png" alt="The Aleph sync menu" width="280">

The Aleph sync menu then shows **Sync folder** (the server and folder), **Sync is on**, **Sync now**, **Sync status** and **Automatic sync**, as with Dropbox. Everything in [Sync two e-readers](Sync-Two-E-Readers#alephs-own-sync-dropbox) works the same way. Aleph syncs through one server at a time: connecting WebDAV takes the place of Dropbox.

**Reading statistics** go through KOReader's own Reading statistics WebDAV server when one is set there; otherwise through Aleph's.

**To stop:** **Tools → Aleph sync → Disconnect WebDAV**. Aleph forgets the address and password on this e-reader; your files on the server stay where they are.

## Your books from a WebDAV folder

1. **Menu → Settings → Library → WebDAV library → WebDAV folder**.
2. Type the address, user name and password (already filled in when WebDAV sync is connected) and the **folder with your books**, for example `/Books`. Tap **Connect**.
3. In the Library, tap the source at the top (**Sort and filter**) and choose **WebDAV**.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/sort-and-filter-sources.png" alt="Sort and filter: This device, Calibre-Web, Kindle, WebDAV" width="280">

- Aleph reads the folder and its subfolders. A **Calibre library** copied to the server as it is (`Author/Title (id)/book.epub`) shows each book with its title and author; other books show their file name.
- **Covers** come from a picture beside the book (Calibre's `cover.jpg`) or from inside the book (EPUB, CBZ).
- **Tap a book** that is not on the e-reader: Aleph asks **Download and open** (with its format and size), downloads it into Calibre-Web's download folder (**Settings → Calibre-Web**) and opens it. A book already downloaded opens at once.
- **Settings → Library → WebDAV library** also has **Change the server or folder**, **Read the folder again** and **Remove**.
- Very large folders: Aleph lists up to 20,000 books in 600 folders, 6 levels deep, and says so when some are left out.

## Safety

- With an address that starts with `https://`, Aleph checks the server's certificate. A home server with its own certificate makes Aleph ask **Connect anyway?**: say yes only for a server you know.
- With an address that starts with `http://`, your password and reading would travel unencrypted, so Aleph asks first. Use `https://` when the server offers it.
- Downloaded books are checked before they are kept: a damaged or incomplete file is not saved.

## Troubleshooting

- **"This address does not answer as a WebDAV server."** Check the address; for Nextcloud it must end in `/remote.php/dav/files/your-user-name`.
- **"The server did not accept the user name or password."** Check them, or make a new app password.
- **"That folder is not on the WebDAV server."** Check the folder's name and capitals, starting with `/`.
- **Books are missing from the WebDAV library:** use **Read the folder again**. Aleph says when some folders could not be read.
