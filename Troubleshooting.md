# Troubleshooting

## Common problems
| Problem | Try this |
|---|---|
| Aleph isn't under **Tools** | Check the folder layout from [[Step 3 of the Installation Guide|Installation-Guide#step-3--copy-aleph-onto-the-e-reader]], then enable Aleph in **Tools → More tools → Plugin management** and restart. |
| New or missing books don't show up | Check the folders in **Settings → Library** and your filters, then tap **Menu → Refresh local library**. |
| Statistics widgets are empty | Turn on KOReader's **Reading statistics** plugin and read a little. |
| Screens look broken, menus clash, or freezes when closing a book | Zen UI (ZenOS) or Simple UI is still on: disable it in Plugin management and restart. |
| Menus look doubled or fight each other | A menu restyling plugin is on: turn off **Settings → Home → Aleph dialogs**. |
| Settings cut off or no way back at a large interface size | Fixed in 1.2.7: Settings comes in pages. Update Aleph. |
| Text too small | **Settings → Home → Interface size**, up to 1.5×. |
| Bookmark colour list doesn't appear | Check **Settings → Reader → Choose a colour when bookmarking**. |
| Page turner battery missing | See [Book margins and page turner battery](Book-Margins-and-Page-Turner-Battery#not-showing). |
| Goodreads sign-in fails | See [Goodreads cookie extension](Goodreads-Cookie-Extension#troubleshooting). |
| "Goodreads is now part of Aleph" at every start | advokatb's Goodreads plugin is still on. Let Aleph turn it off, or turn it off in Plugin management, and restart. See [Goodreads](Goodreads#coming-from-advokatbs-plugin). |
| A book didn't update on Goodreads | Check **Settings → Library → Goodreads sign-in** says Signed in, and **Waiting to send**. Goodreads' answers are in `crash.log` (lines with `Aleph:` and `Goodreads`). |
| The keyboard doesn't come up to type | KOReader hides the on-screen keyboard when it thinks a keyboard is attached (a device with keys, or some Bluetooth page turners). Tap the text field: in Aleph that always brings it up. For KOReader's own fields, turn on **KOReader Settings → Keyboard → Show virtual keyboard** (shown only when KOReader thinks a keyboard is attached). |
| The device slows down or freezes after a while on Home | Usually low memory. Aleph frees memory and holds back covers and other background work when memory is low; the `Aleph: … device has … MB left` lines in `crash.log` show it. Many plugins at once, or a large cover grid in the file browser underneath, use memory too. |
| A Calibre collection comes back after deleting it | It comes from Calibre's #collections column. Change it in Calibre and send the books again, or turn off **Settings → Library → Collections from Calibre**. |
| Screen freezes while FileSync is running | FileSync's server can hang on its own; this is not Aleph. Stop FileSync when not using it. |

## Logs
KOReader writes its log to **`crash.log`** in the KOReader folder.

- Problems Aleph catches are written there as lines starting with **`Aleph:`**, naming the file and line, for example `Aleph: aleph_reader_sheet.lua:147 failed: …`. Each one is written once per session.
- **Memory:** each time a Home page is built, a book opens or closes, every 10 minutes while reading, and around sleep, a line says how much memory the device has left and how much KOReader uses (`Aleph: Home page 2 built, device has 330 MB left, KOReader uses 150 MB, of which Lua 70 MB`). Each background job gets a line too (`Aleph: background job started: covers (3) - 300 MB left`).
- **KOReader kept busy:** if something keeps waking KOReader many times a second, one line names it (`Aleph: KOReader wakes 16 times a second: …`). That is usually another plugin, such as a page turner's event server, and costs little.
- **For a problem when opening a book:**
  1. Turn on **Settings → About → Troubleshooting log**.
  2. Open the book again.
  3. The last `Aleph: debug: reader step` line in `crash.log` names the step that didn't finish.
  4. Turn the log off again afterwards.

## Reporting an issue
[Open an issue](https://github.com/lara-2-ko/aleph.koplugin/issues) with:

- your device model;
- your KOReader version and Aleph version (Settings → About);
- the steps that cause the problem;
- the relevant lines of `crash.log`.

Check the log for private file paths before sharing it.

## Backing up
- **Before resetting or moving devices,** back up KOReader's `settings` folder and your books' `.sdr` folders.
- **Don't delete `cache/aleph/` carelessly:** pinned images live there.
