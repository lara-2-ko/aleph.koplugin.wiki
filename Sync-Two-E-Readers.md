# Sync two e-readers

There are two ways. Aleph's own Dropbox sync (below) needs no other plugin. Or use the **Syncery** plugin, plus either **KOSyncthing+** or Syncery's own cloud sync. With those, one tap syncs your reading positions and files between two e-readers.

## What you need
- **Syncthing:** KOSyncthing+ and Syncery on both e-readers, with Syncthing set up between them.
- **Cloud:** Syncery with Dropbox, WebDAV or FTP set up. KOSyncthing+ is not needed.

## Syncing
Tap **Sync** in the **Quick settings** widget on Home, or **Sync now** in the reader menu.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/reader-menu-plugins.png" alt="Reader menu with Bluetooth, Sync now and Goodreads" width="300">

A panel shows each step. **Stop** cancels.

With Syncthing:

1. Wi-Fi is turned on.
2. Syncthing starts.
3. Syncery saves your position.
4. Syncthing waits for the other e-reader, for up to 3 minutes. **Tap Sync on the other e-reader now.**
5. The files are exchanged both ways.
6. In a book, Syncery offers to jump to the other device's position. On Home, the library is refreshed.
7. Syncthing is stopped again, if the sync started it.

With Syncery's cloud:

1. Wi-Fi is turned on.
2. Syncery syncs.
3. The sync waits for Syncery to finish.
4. In a book you get the jump offer; on Home, the library is refreshed.

With both: the other device is looked for nearby for 20 seconds; after that the cloud carries the sync.

## The other e-reader's progress
After a sync, the library and book pages show where you are on the other device, for example **"60% on Colorsoft"**.

## Aleph's own sync (Dropbox)
Aleph can also sync two e-readers by itself through Dropbox (or, since 1.5.0, a [WebDAV server](WebDAV)), without Syncery: reading position, highlights and notes, page bookmarks, and each book's status and stars.

First, KOReader needs to be connected to your Dropbox: see **[Connect Dropbox to KOReader](Connect-Dropbox)** for a step-by-step guide.

Since Aleph 1.4.7, **Tools → Aleph sync (Dropbox, WebDAV) → Connect Dropbox** does it from your phone in a couple of minutes, and Aleph uses its own Dropbox folder: then skip step 1 below. For a WebDAV server, use **Connect WebDAV** (see [WebDAV sync and library](WebDAV)).

1. In KOReader's menu, open **Tools → Aleph sync (Dropbox, WebDAV) → Dropbox folder** and choose a Dropbox folder from KOReader's Cloud storage list. Do the same on the other e-reader, with the same folder.
2. The first time, tap **Send every book's state now** on each e-reader.
3. After that, a book's state is sent when you close it. **Sync** in the **Quick settings** widget on Home, **Sync now** in the reader menu, or **Sync now** in Tools → Aleph sync (Dropbox, WebDAV) sends what is waiting and brings in the other e-reader's changes. Tapped while reading, it also sends the book you are in, with your place in it, so you can pick up the other e-reader straight away.

**Opening a book the other e-reader has been reading.** A moment after the book opens, Aleph offers the other e-reader's place ("Colorsoft is at 24%. Go there?"). If the other e-reader also made highlights or notes in it, the same message says how many, with two buttons: **Go** takes you there and brings them in, **Highlights only** brings them in and keeps your place. With no place to offer, it asks **Bring in**. To bring them in, the book closes and opens again for a moment. Anything that arrives while a book is open is also taken in as soon as you close it.

While Aleph sync is on, these Sync buttons use it instead of Syncery and Syncthing.

A book's state is also sent when the e-reader goes to sleep with the book open (if Wi-Fi is on), and anything that could not be sent goes up as soon as Wi-Fi comes on.

When you open a book, Aleph offers to jump to where the other e-reader is. If Wi-Fi was off when you opened it, the offer comes when Wi-Fi comes on. A highlight you delete stays deleted: the other e-reader's copy does not bring it back.

**The same book in two different files.** Aleph recognises a book by its Calibre ID and its Goodreads ID, so the two e-readers do not need the exact same file. For example, one copy may have been sent from Calibre before you polished it and the other after. Status and stars always sync. Positions, highlights and bookmarks sync for every chapter whose text is the same in both copies, which is all of them when you only change metadata or the cover. If a chapter differs (for example after adding a Calibre book jacket), its highlights stay on their own e-reader, and the jump offer says the place is approximate.

PDFs, DjVu files and comics are not synced: their places are screen positions that differ between e-readers.

## Without Syncery
With only KOSyncthing+, the Sync button starts Syncthing. Without either plugin, it refreshes the library.

## Both e-readers on Home

With Aleph sync on, **Continue reading** on Home shows what you read last on either e-reader. A book you read later on the other one moves to the front, with its place; a book you started there (in the last two months) joins the list. The same book shows once, recognised by its Calibre ID and Goodreads ID as above.

Aleph also runs the sync on its own when Wi-Fi comes on, when Home opens and after you close a book (at most every 5 minutes), so you rarely need to tap **Sync**. Marking a book finished or giving it stars on Home or in the Library sends it at once; the other e-reader marks its copy the same, with the date and the stars, even if that copy was never opened there.

### Reading goals
The four reading goals (the annual one in Settings → Profile; daily, weekly and monthly in Settings → Home → Goals widget) are synced too, so both e-readers count against the same goals. They live in one small file, `Aleph/profile-goals.json`, in the Dropbox folder, and follow **Sync**; a goal you change is sent about 20 seconds later when Wi-Fi is on. The newest change wins, goal by goal. The first time, the e-reader that syncs first makes the file from its goals and the other takes them: change a goal afterwards on the e-reader you want to lead.

## Reading statistics

KOReader can keep its reading statistics in Dropbox too: **Reading statistics → Settings → Cloud sync**, then choose the same Dropbox account on both e-readers. Aleph then syncs them on its own, a few seconds after you close a book and when Wi-Fi comes on (never while a book is open, at most every 15 minutes), and **Sync** syncs them at once.

Once a day Aleph keeps a copy of the statistics from before, `statistics.sqlite3.aleph-backup`, in KOReader's settings folder. Versions 1.3.43 to 1.3.49 also put copies of one book together and wrongly joined some different books; from 1.3.50 Aleph offers to put the statistics back from that copy (with the reading done since), on each e-reader: **Tools → Aleph sync (Dropbox, WebDAV) → Put reading statistics back**. Until then the statistics are not synced on that e-reader.

A book that the other e-reader is reading and that is not on this one shows in Continue reading too; tap it to open its Calibre-Web page and download it.
