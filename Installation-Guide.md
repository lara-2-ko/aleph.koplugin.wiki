Installing Aleph takes about five minutes: download one zip, copy one folder to your e-reader, restart KOReader.

## What you need

- An e-reader with **KOReader** already installed (Aleph is tested on Kindle Paperwhite and Kindle Colorsoft with KOReader 2026.07.1)
- A computer and a USB cable for your e-reader
- **If Zen UI (ZenOS) or Simple UI are installed turned them off** — they don't work alongside Aleph. Disable them in KOReader under **Tools → More tools → Plugin management**, then restart.

## Step 1 — Download Aleph

1. On your computer, open the [Aleph releases page](https://github.com/lara-2-ko/aleph.koplugin/releases).
2. Find the release marked **Latest** at the top.
3. Under **Assets**, click **aleph.koplugin.zip** to download it.
4. Unzip it. You should now have a folder called **aleph.koplugin**.

## Step 2 — Find KOReader's plugins folder

> **Kindle users: exit KOReader first.** While KOReader is open, your computer won't see the Kindle. Tap the top of the screen, open the **gear/tools menu → Exit → Exit**, and wait until you're back on the normal Kindle home screen. Then plug in the cable.

Plug your e-reader into the computer with the USB cable. It shows up like a USB stick. Open it and go to the **plugins** folder inside KOReader's folder:

| Device | Plugins folder |
| --- | --- |
| Kindle | `koreader/plugins` |
| Kobo | `.adds/koreader/plugins` (a hidden folder — turn on "show hidden files") |
| PocketBook | `applications/koreader/plugins` |
| Android | `koreader/plugins` in internal storage |

You'll see other folders ending in **.koplugin** in there — that's how you know you're in the right place.

## Step 3 — Copy Aleph onto the e-reader

1. Drag the whole **aleph.koplugin** folder into the **plugins** folder.
2. Open it and check that **main.lua** and **_meta.lua** sit directly inside. It should look like this:

```
plugins/
└── aleph.koplugin/
    ├── _meta.lua
    ├── main.lua
    └── …
```

> **Common mistake:** ending up with `aleph.koplugin` inside another `aleph.koplugin` folder. If that happens, move the inner one up a level.

3. Safely eject the e-reader and unplug it.

## Step 4 — Open Aleph and add your books

1. On the e-reader, restart KOReader: tap the top of the screen, open the **gear/tools menu → Exit → Restart KOReader**.
2. Open the top menu again and go to **Tools → Aleph**.
3. In Aleph, tap **Menu → Settings → Library folders → Add folder** and pick the folder where your books are. Subfolders are included automatically.
4. Wait for the first scan to finish. Your home dashboard will fill with your books.

When it's done, you should see something like this:

![Aleph home dashboard](https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/home.png)

Tap any book to open its details:

![Book details](https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/book-details.png)

See [[Screenshots]] for every screen, or [[Troubleshooting]] if something doesn't look right.
