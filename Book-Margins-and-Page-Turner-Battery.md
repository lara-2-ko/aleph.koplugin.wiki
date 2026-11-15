# Book margins and page turner battery

## Book margins
A line of reading stats at the top and bottom of a book's pages.

Open **Settings → Book margins**, or while reading **Tools → Book margins (top and bottom stats)**.

- **Lines:** turn the top line and the bottom line on or off.
- **Text:** Small, Medium or Large; Light gray, Gray, Black or any colour on a colour screen; Regular or Bold.
- **Progress line:** none, a progress line, or one marked by chapter.
- **Position:** move the lines nearer to or further from the screen's edge.
- **KOReader's status bar:** hide it if you like.
- **Content:** each line has a **left, middle and right** slot. Tap one and choose up to three items, in order.

**Items:** progress, page, page of pages, pages left in chapter, time left in chapter or book, chapter, book title, author, clock, date, battery, Wi-Fi, frontlight, time read this sitting.

**Defaults:** progress, clock and battery on top; chapter time, session time and book time below.

Aleph's margins hide themselves while the separate **Bookends** plugin is on.

## Page turner battery
With a Bluetooth page turner connected through the **BT Manager – HID Passthrough** plugin, the bottom line ends with a dot, the Bluetooth mark and the page turner's battery:

```
12 min left in chapter · 1 h 40 min · ⦿ 80%
```

(The ⦿ above stands for the Bluetooth mark.)

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/page-turner-battery-detail.png" alt="The bottom line with the page turner battery" width="560">

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/page-turner-battery.png" alt="A page with the page turner battery" width="300">

- It is **added after** whatever the bottom right shows; it doesn't replace it.
- It appears **only while a page turner reports its battery**. No device, no dot.
- If the page turner was asleep when you opened the book, the level shows up with **the first page it turns**.
- After that it is checked every 5 minutes.
- **To turn it off:** Settings → Book margins → **Page turner battery**.

### Not showing?
- **Book margins and the bottom line** must be on.
- **The page turner** must report its battery over Bluetooth; not all do.
- **HID Passthrough's daemon** must be running (the Bluetooth switch in Aleph's reader menu).
