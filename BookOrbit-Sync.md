# BookOrbit sync

If your books are on a **BookOrbit** server, Aleph can sync your reading with it, the same way BookOrbit's own KOReader plugin does.

**What syncs:** your place in each book, its status and its stars, both ways, for the books BookOrbit has (the same file as on your e-reader).
**Not yet:** highlights, notes, bookmarks and reading time come in later updates.

> **Experimental.** This has not yet been tried against a real BookOrbit server. If something does not work, please [open an issue](https://github.com/lara-2-ko/aleph.koplugin/issues) and add the lines of KOReader's `crash.log` that start with `Aleph: BookOrbit:`.

## Which username and password?

BookOrbit has **separate accounts** for different things. Sync needs the **KOReader account**:

| Account | Where it is made in BookOrbit | Used in Aleph for |
|---|---|---|
| Your BookOrbit login | When you join BookOrbit | Nothing: Aleph does not use it |
| OPDS account | BookOrbit's OPDS settings | Browsing and downloading books ([BookOrbit as the library](Calibre-Web#bookorbit-as-the-library-experimental)) |
| **KOReader account** | **Settings → KOReader** | **BookOrbit sync** (this page) |

If Aleph says *"BookOrbit did not accept that username or password"*, you are most likely using the wrong one of these.

## Set it up

1. In BookOrbit (in a browser), open **Settings → KOReader** and make a KOReader username and password.
2. On the e-reader, open Aleph's **Settings → Library → Calibre-Web / BookOrbit** and set **Server** to **BookOrbit**. The **BookOrbit sync** settings show only after this (or once you have signed in).
3. In the same settings, under **BookOrbit sync**, tap **BookOrbit account**.
4. Type BookOrbit's address (for example `https://books.example.com`), then the **KOReader username** and its **password** from step 1. Tap **Sign in**.
5. Aleph says *"Signed in to BookOrbit as … Sync is on."*

## How it works

- Your place goes up to BookOrbit as you read, when you close the book and before the e-reader sleeps.
- When you open a book and BookOrbit has a place further ahead (from another device), Aleph asks whether to go there.
- **Sync** (in Home's Quick settings, the Sync status widget or the reader menu) syncs the open book, or every book when you tap it on Home.
- While BookOrbit sync is on, [Aleph's own sync](Sync-Two-E-Readers) through Dropbox or WebDAV leaves your books alone; reading goals and statistics still go through it.

## Settings

Under **Settings → Library → BookOrbit sync**:

- **BookOrbit account**: who you are signed in as.
- **Sync with BookOrbit**: on or off.
- **Only sync when Wi-Fi is on**: with this on, Aleph never asks for Wi-Fi; **Sync now** still does.
- **Sync now**, and the time of the last sync (or why it did not work).
- **Check the server's certificate**: leave it on. Turn it off only for a home server of your own with its own certificate.
- **Sign out of BookOrbit**: sync stops on this e-reader. Your books and what was already synced stay as they are.

## If it does not connect

| Message | What to do |
|---|---|
| BookOrbit did not accept that username or password | Use the **KOReader** account from BookOrbit's **Settings → KOReader**, not your BookOrbit login or the OPDS account. |
| BookOrbit could not be reached | Check the address (with `http://` or `https://` and the port, if your server has one) and that the server is on and reachable from the e-reader's Wi-Fi. |
| That is not a server address | Type the whole address, for example `https://books.example.com`. |
| Certificate not checked | A home server often has its own certificate. Tap **Connect anyway** only for a server you know. |
| BookOrbit has no position for this book yet | BookOrbit does not know this book yet, or it has a different file of it. |

With an `http://` address, your username and password travel unencrypted on your network.
