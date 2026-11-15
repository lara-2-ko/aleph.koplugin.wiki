# Sync two e-readers

You need the **Syncery** plugin, plus either **KOSyncthing+** or Syncery's own cloud sync. With them, one tap syncs your reading positions and files between two e-readers.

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

## Without Syncery
With only KOSyncthing+, the Sync button starts Syncthing. Without either plugin, it refreshes the library.
