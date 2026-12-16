# Library and sorting

## Sort and filter
In the library, tap the **sort/filter** button. Choose **Done**, or tap outside the sheet, to apply. The main library remembers your choices.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/library-sort-last-name.png" alt="Library: Author → Last name" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/authors-sort-last-name.png" alt="Authors list: Last name" width="280"></td></tr><tr><td align="center">Library: Author → Last name</td><td align="center">Authors list: Last name</td></tr></table>

**Sort by:** Title, **Author (by first or last name)**, Series, Added or Read. Any of these can be reversed.

**Progress** (new in 1.3.0): with **Show** set to **Reading**, Sort by has a sixth choice, **Progress**: **Most read** or **Least read** first.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/library-sort-progress.png" alt="Sort by Progress" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/library-reading-progress.png" alt="Reading, most read first" width="280"></td></tr><tr><td align="center">Sort by Progress</td><td align="center">Reading, most read first</td></tr></table>

**Filter by:** reading status, collection, genre and format, plus the extra filters below.

### Sorting authors by last name
- **In the library:** under **Author**, choose **First name** or **Last name**.
- **In the Authors list:** its own Sort and filter offers First name, Last name and Most books (A–Z or Z–A).

How Aleph finds the last name:

- **"Collins, Suzanne":** the part before the comma.
- **"Suzanne Collins":** the last word.
- **Jr., Sr., II, III…** are set aside.
- **Particles are kept with the name:** "Ursula K. Le Guin" sorts under **L** (Le Guin), and "Vincent van Gogh" under **V** (van Gogh).

The A–Z letter jump follows the last name. Names are still shown as written.

### Extra filters: Language, Pages, Released
These are off by default, because Aleph has to open every book once to read its details. Turn them on in **Settings → Library → Extra filters**. The first time can take several minutes with a big library; keep the device plugged in.

- **Language:** by name (en, en-US and eng are all "English").
- **Pages:** under 200, 200–399, 400–599, 600 or more. Calibre's page-count column is used when there is one, otherwise KOReader's count.
- **Released:** by decade, from the book's publication date.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/filter-pages.png" alt="Pages filter" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/filter-released.png" alt="Released filter" width="280"></td></tr><tr><td align="center">Pages filter</td><td align="center">Released filter</td></tr></table>

## Calibre-Web

The Library can also show your Calibre-Web books: **Sort and filter → Library → Calibre-Web**. See [Calibre-Web in the Library](Calibre-Web).

## Kindle and WebDAV (new in 1.5.0)

**Sort and filter → Library** can also show:

- **Kindle**: on a Kindle with kindle.koplugin installed, the books bought on Amazon that are on this Kindle. Tap one to open it. **Hold** a book to select it, then **…** for **Add to collection**, **Remove from this Kindle** (Aleph says what goes and asks first) and **Select all**.
- **WebDAV**: the books in a folder on your WebDAV server. See [WebDAV sync and library](WebDAV).

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/sort-and-filter-sources.png" alt="Library sources" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/kindle-library.png" alt="The Kindle library" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/kindle-select-remove.png" alt="Kindle books selected" width="280"></td></tr><tr><td align="center">Library sources</td><td align="center">The Kindle library</td><td align="center">Kindle books selected</td></tr></table>

## Comics (new in 1.5.18)

Comics and manga (CBZ, CBR and the like, or any book in a folder named Comics, Comic or Manga) have a list of their own: **Menu → Comics**, or **Sort and filter → Library → Books / Comics**. Each comic series shows once. See [Comics](Comics).

## Collections
**Filter by collection** in Sort and filter, or open **Collections** from Home's Library page.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/collections.png" alt="The collection list" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/collection-rename-delete.png" alt="Rename or delete" width="280"></td></tr><tr><td align="center">The collection list</td><td align="center">Hold a collection: Rename or Delete</td></tr></table>

### Rename or delete (new in 1.3.0)
**Hold a collection** in the list for **Rename** and **Delete**. Deleting a collection keeps its books. **Favorites** is KOReader's own and can't be renamed or deleted.

### Collections from Calibre (new in 1.3.0)
**Settings → Library → Collections from Calibre** (on unless you turn it off). In Calibre, make a column with the lookup name **collections** (`#collections`), either like tags or as text with commas. Each book then joins the KOReader collections of those names, made when missing.

- Aleph reads it from the book itself (Calibre writes it into the EPUB when it sends the book), from a `metadata.opf` next to the book, or from Calibre's `metadata.calibre` on the device.
- **Calibre leads for what it placed:** send a book again without a collection and Aleph takes it out. Collections you made on the device, and books you added to them yourself, are never touched.
- Renaming or deleting a collection that comes from Calibre: Aleph warns that it will come back with its books the next time it reads Calibre's column. To change it for good, change it in Calibre and send the books again.
- Each book is read once, and again only when its file changes, in the background.

## Series pages (new in 1.5.18)

A series page lists its books in reading order. Tap **Reading order** above the books to sort them another way: **Series, last first**, **Title A–Z** or **Z–A**, **Recently added** or **Added (oldest)**, **Published (newest)** or **(oldest)**. Aleph remembers your choice for every series page. The read count and **Up next** at the top always follow the reading order.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/series-page-comics.png" alt="A series page" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/series-sort-menu.png" alt="Sort by on a series page" width="280"></td></tr><tr><td align="center">A series page</td><td align="center">Sort by on a series page</td></tr></table>

## Book pages
- **Tap the author's name** (new in 1.3.0) to see their other books.
- **Half-star ratings:** tap the **left half** of a star for a half star, the right half for a whole one. Tap the same rating again to clear it. KOReader's own screens show whole stars only (4.5 shows as 4).
- **Language** is shown by name.
- **Pages** comes from Calibre's page count when there is one. Otherwise it says "Pages in KOReader", which changes with font and margins.

## Deleting a book
On a book's page: **⋯ → Delete book**, then choose:

- **Delete book, keep its data:** only the file. Highlights, progress and status stay, so they come back if you copy the book again.
- **Delete book and its data:** the file and everything KOReader kept about it.

Each one asks before deleting. Reading statistics are kept either way.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/book-more-menu.png" alt="A book's ⋯ menu" width="300">

**Finished books stay counted.** Aleph keeps a record of every book you finish, so deleting one after reading it doesn't lower your yearly goal or remove it from Finished this year. Tap a deleted book there to see when you finished it, or to remove it from the record.

## Hiding a book (new in 1.5.0)
A book you don't want to see, but don't want to delete: on its page, **⋯ → Hide from library and Home**.

- It leaves the library, every filter and search, Authors, Series, Genres, Similar books, History and Home's widgets.
- It **still counts** where it was read: your reading goal, [Year in books](Year-in-Books), the statistics widgets, sync and Goodreads.
- **Menu → Hidden books** (shown while some book is hidden, with how many) lists them. Open one and use **⋯ → Show in library and Home** to bring it back.
- Only books on this e-reader can be hidden. Aleph remembers the book by its file: if you move or rename the file, the book shows again.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/menu-hidden-books.png" alt="Menu with Hidden books" width="260">

## Covers
**Settings → Library → Covers**:

- **Whole:** each cover at its own shape.
- **Fill:** all covers the same size, edges trimmed.
- **Stretch:** all covers the same size, stretched.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/settings-library.png" alt="Settings → Library" width="300">

## Refreshing
After copying new books, use **Menu → Refresh local library**. Home also checks by itself the first time each session, when a library folder changed, or ten minutes after the last scan.
