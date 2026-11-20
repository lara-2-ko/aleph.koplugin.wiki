# Goodreads

**Since 1.3.0, Goodreads is built into Aleph.** You no longer need the Goodreads plugin by advokatb. Aleph uses its code (MIT licence) and its files, so if you used that plugin, your sign-in, settings and book links carry over as they are.

Everything is under **Menu → Settings → Library**, on its second page.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/settings-goodreads.png" alt="Settings → Library → Goodreads" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/send-to-goodreads.png" alt="Send to Goodreads" width="280"></td></tr><tr><td align="center">Settings → Library → Goodreads</td><td align="center">Send to Goodreads</td></tr></table>

## Coming from advokatb's plugin
If that plugin is still on, Aleph shows **"Goodreads is now part of Aleph"** at startup and offers to **turn it off** (it stops after a restart). While it is on, Aleph sends nothing to Goodreads itself, so nothing is sent twice. Its row in Settings says so too.

## Signing in
**Settings → Library → Goodreads sign-in** shows **Signed in** or **Not signed in** under it. To sign in, or when the sign-in expires, send it from your computer's browser with the **[Goodreads cookie extension](Goodreads-Cookie-Extension)**.

## Keeping Goodreads up to date
Turn on **Keep Goodreads up to date**. Aleph then sends, in the background, so reading never waits:

- **Currently reading** when you start a book;
- **your progress** (the percentage) at most once a minute, and when the book closes;
- **Read** with the day you finished and your stars, when you finish;
- **status changes** from a book's page, Home or KOReader: Reading → Currently reading, On hold → Did not finish (if your account has that shelf), Unread → Want to read (only for a book Goodreads doesn't have yet);
- **stars changed** on a Read book.

**A book is never marked Read twice.** Aleph asks Goodreads first, every time: a book that is already Read there only gets its stars, never a second shelving or date. Nothing moves a book off Read by itself.

| Option | What it does | Default |
|---|---|---|
| **Keep Goodreads up to date** | Sends the above in the background. Off: only **Send to Goodreads** from a book's page | On |
| **Track every book** | Every book linked to Goodreads is sent. Off: only books you track one by one, from the reader menu's **Goodreads** button | Off |
| **Send the percentage** | Progress while reading | On |
| **Send the stars** | With Read, and when they change on a Read book | On |

**Which book is it?** A book is linked on opening by the Goodreads ID Calibre wrote in it, or by its ISBN. If Goodreads won't take a book under that ID, Aleph searches by title and author and links the right one.

**Offline:** changes wait and are sent when Goodreads can be reached. Aleph never turns Wi-Fi on for it. **Waiting to send** shows what is waiting, sends it now, or drops what failed five times.

## From the reader
The reader menu's **Goodreads** button shows the book on Goodreads, **Send progress now**, and **Track this book** / **Stop tracking this book**.

## Send to Goodreads
On a book's page: **⋯ → Send to Goodreads**. The book doesn't need to be open. A confirmation shows the Goodreads book and what will be sent (status, date read, stars) before anything is sent; **Not this book? Choose another…** searches Goodreads.

## Import from Goodreads
This brings your Goodreads statuses, finished dates and ratings into Aleph. Nothing is sent anywhere.

1. On goodreads.com: **My Books → Import and export → Export Library**. You get `goodreads_library_export.csv`.
2. Copy that file to the e-reader: next to your books, in the Kindle's `documents` folder, or in `Downloads`.
3. Open **Settings → Library → Import from Goodreads**.
4. Aleph shows what it would change. Confirm to import.

### What it changes
- **For books on the device,** it only fills in what is empty:
  - the status of books still unread here (Read, Currently reading, or a did-not-finish shelf);
  - the finished date, from Date Read;
  - the rating, where there is none.
- **Books read on Goodreads that are not on the device** go on Aleph's record of finished books, in the year you read them. They count toward that year's goal.
- **Read books without a Date Read** are left out.
- **Importing again** never adds anything twice.

### When the finished dates differ
If a book is Finished both here and on Goodreads but on different days, this device's day is kept unless you choose otherwise:

1. On the import summary, tap **Choose finished dates**.
2. Each book is listed with both days. For each one (or **all at once**), keep **this device's** day or take **Goodreads'**.

## If something goes wrong
Aleph writes Goodreads' answers to `crash.log` (lines starting with `Aleph:`), so a book that wasn't updated can be traced. See [Troubleshooting](Troubleshooting).
