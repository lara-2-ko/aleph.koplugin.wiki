# Home screen and widgets

Home has four pages: **Home, Insights, Library and Decor**. Swipe sideways to change pages.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/home-1-3.png" alt="Home" width="200"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/home-insights.png" alt="Insights" width="200"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/home-library.png" alt="Library" width="200"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/home-decor.png" alt="Decor" width="200"></td></tr><tr><td align="center">Home</td><td align="center">Insights</td><td align="center">Library</td><td align="center">Decor</td></tr></table>

## Customizing Home
Hold any widget, or go to **Settings → Home → Customize Home**.

- Tap a widget to select it. Then use **Earlier**, **Later**, **Size**, **Page**, **Colour** or **Remove**.
- **+ Add widget** shows every widget, grouped by kind.
- **+ Add wallpaper** puts a picture behind Home. See [Wallpaper](Wallpaper).
- Tap **Done** to save.

Each screen orientation and column count keeps its own layout.

## Widgets
| Group | Widgets |
|---|---|
| Reading | Continue reading, Also reading, Finish forecast, Highlight of the day, Word of the day |
| Statistics | Streak, This week, Today, Reading calendar, Year in reading, Goal pace, **Goals**, **Daily goal**, **Weekly goal**, **Monthly goal**, **Reading DNA**, **Monthly challenge**, **Reading rhythm**, **Year projection**, **Hours read**, **Time read**, **Books and pages**, **Diversity score**, **Reading bingo**, Reading records, When you read, Finished this year |
| Library | Pick back up, Want to read, Up next in series, Discover, Recently added, **Read**; links to Library, Series, Authors, Collections, History and Search |
| Device | Light, Quick settings, On device, Clock, **Weather**, **[Battery](Battery-Widget)** |
| Decor | Silverfish, reading companions, Chapter line, Gathering dust, Tree rings, Pages turned, Glyph of the day, Analog clock, **[Literary clock](Literary-Clock)**, Moon phase, **Picture** |

## New in 1.5.0

- **Move widgets freely.** Turn on **Settings → Home → Move widgets freely**. In **Customize Home**, a selected widget's bar then has one **Move** button instead of **Earlier** and **Later**: its arrows move the widget to any spot on the page, **Page** to any page, and **Auto** lets it find a place by itself. Tap ✓ when it is where you want it.
  - **Ways back:** your layout from before the first free move is kept. **Pages → Undo free placement** puts it back, and **Let all widgets flow** puts the page's widgets back in order.
  - With the setting off, **Earlier** and **Later** move widgets as in BookOrbit.
- **Width and height.** When editing Home, − and + steppers change a widget's width and height one step at a time. **Settings → Home → Standard widget sizes** gives each widget's own sizes (S, M, L…) instead.
- **More pages.** **Pages → Add a page** adds a page after the last, up to eight. **Page** on a widget lists every page with how many widgets it has.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/settings-home-1.png" alt="Settings → Home" width="260">

### Picture widget
**+ Add widget → Decor → Picture** shows a picture of your own on Home (PNG or JPEG). The file chooser opens at once: pick a picture on the e-reader. Aleph keeps its own copy, so you can move or delete the original.

- **Tap the widget** for **Change picture**, **Fill the tile** (the edges are trimmed) or **Show the whole picture** (with space around it).
- Like every widget, it can be any size, and you can add more than one.
- A very large picture (in file size or pixels) is refused with a message: choose a smaller one.

### Other new widgets
- **[Battery](Battery-Widget)** (Device): time left, use since the last charge, and a page with the battery's log (sleep, Wi-Fi, Bluetooth, charging and games). After mdgalati's widget, [issue 14](https://github.com/lara-2-ko/aleph.koplugin/issues/14).
- **The Booksheet** (Reading): the headlines of The Booksheet's paper of book news, with the booksheet plugin installed. **Settings → Home → Book Marks in The Booksheet** adds reviews from Book Marks. Asked for by alexdolina, [issue 12](https://github.com/lara-2-ko/aleph.koplugin/issues/12).
- **Highlight of the day** can pick from the colours you choose: **Settings → Home → Highlight of the day colours**.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/home-battery-bookshelf-games.png" alt="Battery, The Booksheet and other widgets" width="260">

## New in 1.4.0

- **Pages.** In **Customize Home**, **Pages** lists Home's pages with how many widgets each has. Tap one to go to it, use its arrows to change the order, and **Rename** or **Reset** the page (or **Reset all pages**).

![Home pages](https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/edit-home-pages.png)

- **Sync status** (Device): when Aleph sync last worked, with **Sync now**. The full screen is **Tools → Aleph sync (Dropbox, WebDAV) → Sync status**.
- **Calibre-Web** (Library): opens your Calibre-Web books; it shows only when a server is set. See [Calibre-Web](Calibre-Web).
- **Book pages** show **Book N** and **Next: Book N** for a series, and the time left and the day you would finish.

## New in 1.3.0

### Goals
- **Goals** (large or medium): four goals together: minutes read **today**, days read **this week**, books finished **this month** and **this year**. Each shows done / goal and gets a ✓ once it is met. On a large tile each goal is a **ring** that fills as you go.
- **Daily goal**, **Weekly goal** and **Monthly goal** show one goal each, larger, with what is left ("18 min to go", "2 days to go", "1 book to go · 12 days left"). The weekly one also shows the week's days as dots, filled on the days you read.
- Set them in **Settings → Profile → Goals widget** (minutes a day, days a week, books a month). 0 turns one off. The yearly goal is the **Annual reading goal**. Tap a goal widget to get there.

### Reading insights (after BookOrbit's widgets)
- **Reading DNA:** the kind of reader you are ("Rapid Explorer", "Deep Specialist"…), from five traits shown as bars: Length, Variety, Rhythm, Time and Speed. It appears once five books are finished.
- **Monthly challenge:** one challenge a month that suits how you read (Quick Read, Genre Explorer, Clear the Backlog, Streak Builder, New Voice, Page Turner) and how far along you are.
- **Reading rhythm:** the last 14 days as bars, the days you read, your consistency and your average a day.
- **Year projection:** where the last 30 days' pace takes you by the end of the year, in books, pages and hours, trending up or down.
- **Diversity score:** how widely you read, from genres, authors, eras and languages, once three books are finished.
- **Hours read:** all the hours read on this device, since when, this year's hours and how many books. Each page counts at most ten minutes, so a book left open doesn't add hours.

### Time read and Books and pages (after the Reading Log plugin's charts)
Both are as wide as **Year in reading** (extra large or large).
- **Time read:** this year's hours, **month by month as bars**, with the year's total beside the title. The current month stands out in the widget's colour, with its hours over it.
- **Books and pages:** the **books you finished** and the **pages you read** each month, as two lines: books on the left scale, pages on the right. The year's totals ("30 books · 40,388 pages") are beside the title.
- Hours and pages come from KOReader's reading statistics; books are those the yearly goal counts. Tap either one for Reading insights.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/home-time-read.png" alt="Time read" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/home-books-pages.png" alt="Books and pages" width="280"></td></tr><tr><td align="center">Time read</td><td align="center">Books and pages</td></tr></table>

### Reading bingo
A card of reading challenges, filled as you finish books. Add it from **+ Add widget → Statistics** (large, extra large or medium).

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/reading-bingo.png" alt="The bingo card" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/reading-bingo-square.png" alt="A square's choices" width="280"></td></tr><tr><td align="center">The bingo card</td><td align="center">A square's choices</td></tr></table>

- **New card:** 12 squares (4 × 3) or 24 (5 × 5 with a free centre). Half are genres, a quarter places and cultures, a quarter literary experiments.
- **Five in a row is a bingo:** rows, columns and, on 5 × 5, diagonals.
- **Tap a square** to choose a finished book for it, draw **another challenge**, **write your own**, or empty it.
- **Filled by itself:** when you finish a book, Aleph puts it on a square it fits (by its genres and tags, page count, release year…) or asks which square. From Calibre you can name the square yourself with a `#bingo` column or a `bingo: …` tag.

### Weather
**+ Add widget → Device → Weather**: the temperature now, the sky in words and an icon, and today's high and low. A wide tile adds the next two days.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/weather-settings.png" alt="Weather options" width="280">

- Tap it to choose your town, switch between °C and °F, or update now.
- It **never turns Wi-Fi on**. It updates only when Home is shown with Wi-Fi already connected, at most once an hour, in the background.
- Forecasts come from [Open-Meteo](https://open-meteo.com) (free, no account). Only the town's position is sent.

### Colours
On a colour screen every widget has its own colour family, chosen so neighbouring widgets don't clash: Goals, Daily goal and Diversity score gold, Weekly goal violet, Monthly goal rose, Reading DNA and Hours read teal, Reading rhythm and Year projection orange, Books and pages green, and Time read, Monthly challenge, Reading bingo and Weather blue. **Settings → Home → Colour** chooses **Accents**, **Tinted** (the whole tile washed in its colour) or **Off**.

**Choosing a widget's colour** (new in 1.3.0): in **Customize Home**, tap a widget, then **Colour**. Pick **Default** (its own colour) or one of **Yellow, Orange, Green, Blue, Red, Purple, Gold, Teal, Pink, Brown** and **Dark blue**; the chosen one is ringed, and the widget changes at once. Tap ✓ to go back to the widget's bar. The colour belongs to that one widget on that page, so two shelves can have different colours, and portrait and landscape keep their own choices like the rest of the layout. **Colour** shows only on a colour screen with Colour set to Accents or Tinted.

### Font
**Settings → Home → Font** sets the font of Home, its widgets, the library and Aleph's windows, from any of KOReader's fonts. Each name is shown in its own font. Quotes keep Noto Serif. The top menu has its own **Font** and **Text size** under **Settings → Top menu**.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/settings-home.png" alt="Settings → Home" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/home-font.png" alt="Choosing a font" width="280"></td></tr><tr><td align="center">Settings → Home</td><td align="center">Choosing a font</td></tr></table>

### Also changed
- **Finish forecast** works out a new book's pace from the days since you started it, not always from two weeks.
- **Gathering dust** shows the book's cover, not a stand-in card.
- **Collections link** (Library page): tap it, then hold a collection to rename or delete it. See [Library and sorting](Library-and-Sorting#collections).

## New and changed in 1.2.0
- **Read** (Library group, small): the share of your library you have finished ("37% of your books"), shown over finished covers. Tap it to see every finished book.
- **Discover** offers only books you can start. These are unread books, and in a series only the next one to read.
- **Up next in series** shows the next book of a series only after you have finished the one before, and only if that next book is unread.
- **Finished this year** and the yearly goal keep books you finished and then deleted. Tap a deleted book to see when you finished it, or to take it off the record.

## Interface size
**Settings → Home → Interface size** makes everything in Aleph bigger or smaller. It goes from **1×** to **1.5×** in nine steps; use − and + to change it. The layout stays the same, only drawn larger.

## Yearly goal
**Settings → Profile → Annual reading goal**: use − and +, or **tap the number to type it**.

## Widget actions
**Settings → Widget actions** decides what the widgets do.

- **Quick settings buttons:** up to five. For each one, choose:
  - its **action**;
  - its **icon** (pick from a grid, with a search);
  - its **name** (leave it empty to use the action's own name).

  You can move a button earlier or later, remove it, add one, or reset to the defaults (Wi-Fi, Light, Night, Rotate, Sync).
- **Widget taps:** for each widget, choose what a tap opens: its usual page, **nothing**, or any action.

Actions come from Aleph itself and from KOReader and every installed plugin that offers gesture actions.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/widget-actions-quick-settings.png" alt="Quick settings buttons" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/widget-actions-widget-taps.png" alt="Widget taps" width="280"></td></tr><tr><td align="center">Quick settings buttons</td><td align="center">Widget taps</td></tr></table>
