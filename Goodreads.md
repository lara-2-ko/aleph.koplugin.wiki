# Goodreads

Aleph works with Goodreads in four ways.

- **Import from Goodreads** works on its own.
- **Send to Goodreads**, **Track in the background** and **Goodreads sign-in** need the **Goodreads plugin by advokatb** (0.5.0) installed in KOReader. Their rows appear only when it is installed.

All of them are under **Menu → Settings → Library**.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/settings-library.png" alt="Settings → Library, Goodreads rows" width="300">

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

## Send to Goodreads
On a book's page: **⋯ → Send to Goodreads**. The book doesn't need to be open.

It sends:

- **The status:**
  - Finished → Read;
  - Reading → Currently reading;
  - Unread → Want to read;
  - On hold → Did not finish, if your account has that shelf.
- **For a finished book,** its **rating** and the **day you finished it**.

The first time, Aleph finds the book on Goodreads by the ID or ISBN in the EPUB, or offers search results to choose from. A confirmation shows the Goodreads book and what will be sent before anything is sent.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/book-more-menu.png" alt="⋯ → Send to Goodreads" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/send-to-goodreads.png" alt="The confirmation" width="280"></td></tr><tr><td align="center">⋯ → Send to Goodreads</td><td align="center">The confirmation</td></tr></table>

The reader menu also has a **Goodreads** button, which sends your reading progress.

## Track in the background
The Goodreads plugin updates Goodreads as you read, and the reader waits for goodreads.com each time. That is a second or two normally, but up to **45 seconds** on Wi-Fi with no internet.

Turn on **Settings → Library → Track in the background** (it is off by default). Aleph then makes the plugin's automatic updates for the open book **in a background process**, so turning a page or closing a book never waits.

- **What is sent:** Currently reading when a book is started, the percentage at most once a minute, and Read at the end.
- **After a failure,** the next try waits 5 minutes, then 10, up to 30.
- **Which books are tracked,** and whether percentages are sent, stay the plugin's own settings.
- **The plugin's files** are not changed.
- **If the plugin's version isn't recognised,** it is left to track its own way and the row says so.

## Goodreads sign-in
When the plugin's Goodreads session expires, renew it from your computer's browser instead of pasting cookies by hand.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/goodreads-sign-in.png" alt="The Goodreads sign-in screen" width="300"> See **[Goodreads cookie extension](Goodreads-Cookie-Extension)**.
