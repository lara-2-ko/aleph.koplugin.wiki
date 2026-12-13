# Connect Dropbox to KOReader

## The easy way: from your phone (Aleph 1.4.7 and newer)

Aleph has its own Dropbox app, so there are no codes to make or type. It takes a couple of minutes, with your phone and your e-reader on the same Wi-Fi.

1. On the e-reader, with Wi-Fi on: open KOReader's **Tools** menu (the second of its pages) and tap **Aleph sync (Dropbox, WebDAV)**.

   <img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/dropbox-connect-1-menu.png" alt="Tools menu: Aleph sync" width="260">

2. Tap **Connect Dropbox**.

   <img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/aleph-sync-menu.png" alt="The Aleph sync menu" width="260">

3. The e-reader shows a **QR code** and an address. Keep this screen open: it waits for 10 minutes.

   <img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/dropbox-connect-2-qr-code.png" alt="A QR code on the e-reader" width="260">

4. Scan the QR code with your phone's camera (the phone must be on the same Wi-Fi). Aleph's page **Connect Aleph to Dropbox** opens. Tap **Connect to Dropbox** and sign in to Dropbox if it asks.

   <img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/dropbox-connect-3-phone-page.png" alt="Aleph's page on the phone" width="260">

5. Dropbox may show **Before you connect this app**, because Aleph's Dropbox app is still new. Tap **Continue**.

   <img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/dropbox-connect-4-dropbox-warning.png" alt="Dropbox's warning" width="260">

6. Dropbox asks to let Aleph use its own folder (**Apps → Aleph for KOReader**). Tap **Allow**.

   <img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/dropbox-connect-5-allow.png" alt="Allow" width="260">

7. Dropbox shows an **access code**. Copy it.

   <img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/dropbox-connect-6-code.png" alt="The access code" width="260">

8. Go back to Aleph's page, paste the code and tap **Send to my e-reader**.

   <img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/dropbox-connect-7-paste-code.png" alt="Paste the code" width="260">

9. The e-reader says it is connected, and the Aleph sync menu shows **Sync is on**, **Sync now**, **Sync status** and the automatic sync options.

   <img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/dropbox-connect-8-connected.png" alt="Connected" width="260">

Do the same on your other e-reader, with the same Dropbox account. Then tap **Send every book's state now** once on each (see [Step 8](#step-8-the-first-sync) below).

Aleph's files go into **Apps → Aleph for KOReader** in your Dropbox, and nothing else in your Dropbox is visible to it. **Tools → Aleph sync → Disconnect Dropbox** signs Aleph out of Dropbox on that e-reader. Reading statistics also go through this connection when KOReader's Reading statistics has no Cloud sync of its own.

Using a WebDAV server (Koofr, Nextcloud, a NAS) instead of Dropbox? See [WebDAV sync and library](WebDAV).

## The other way: through KOReader's Cloud storage

This is the way from before Aleph 1.4.7. It still works, and you only need it if you prefer to use a Dropbox app of your own.

Aleph's sync between two e-readers (positions, highlights, notes, bookmarks, status and stars, reading goals and statistics) goes through **your own Dropbox**. Before Aleph can use it, KOReader has to be connected to your Dropbox account. This page walks you through it, one step at a time.

It looks long, but you only do it **once**. Most of it happens on a computer, in a web browser. Set aside about 20 minutes.

> **Why is this so complicated?** Dropbox no longer gives out simple passwords for apps like KOReader. Instead you make a small, private "app" in your Dropbox account and get three codes from it: an **app key**, an **app secret** and a **refresh token**. KOReader uses them to sign in to Dropbox by itself, again and again, without you. Nobody else is involved: the app, the codes and the files stay in your own Dropbox account.

---

## What you need

- A **Dropbox account** (the free one is enough; Aleph's files are tiny).
- A **computer** (Windows, Mac or Linux) with a web browser.
- Your **e-readers** with KOReader and Aleph, connected to Wi-Fi.
- A **USB cable** for your e-reader (recommended: it saves you typing very long codes on the e-reader's keyboard).
- A blank note on your computer (Notepad on Windows, TextEdit on Mac) to keep the codes in as you go. It is only your notepad: it never goes on the e-reader, and you don't need to save it anywhere special.

## Overview

1. Make a Dropbox app (on the computer).
2. Give it permission to read and write files.
3. Copy its **app key** and **app secret**.
4. Get an **authorization code** (in the browser).
5. Turn that code into a **refresh token** (one command on the computer).
6. Put the three codes into KOReader.
7. Choose a Dropbox folder for Aleph, on both e-readers.
8. Send your books' state for the first time.

---

## Step 1: Make a Dropbox app

1. On your computer, sign in at **[dropbox.com](https://www.dropbox.com)**.
2. Go to **[dropbox.com/developers/apps](https://www.dropbox.com/developers/apps)** and click **Create app**.
3. **Choose an API:** select **Scoped access**.
4. **Choose the type of access you need:** select **Full Dropbox**.
5. **Name your app:** any name you like, for example `KOReader Aleph Lara`. Dropbox needs it to be unique among *all* Dropbox apps, so if it is taken, add something of your own (your name, a number).
6. Tick the agreement and click **Create app**.

You are now on your app's page, with tabs at the top: **Settings**, **Permissions**, **Branding**, **Analytics**.

## Step 2: Give it permission (do this BEFORE step 4)

1. Open the **Permissions** tab.
2. Tick these five boxes (under **Account Info** and **Files and folders**):
   - `account_info.read`
   - `files.metadata.write`
   - `files.metadata.read`
   - `files.content.write`
   - `files.content.read`
3. Scroll to the bottom and click **Submit**. A small "Permission change successful" message appears.

> ⚠️ **The most common mistake.** If you skip **Submit**, or do this step *after* step 4, your codes will not be allowed to touch files, and KOReader will later say *"Could not fetch server's content"*. If that happens, come back here, tick and **Submit**, then do steps 4 and 5 again.

Leave the **Team** permissions alone: they are only for business accounts.

## Step 3: Copy the app key and the app secret

1. Open the **Settings** tab.
2. Find **App key**: a mix of letters and numbers, like `a1b2c3d4e5f6g7h`. Copy it to your text file.
3. Find **App secret** and click **Show**. Copy it to your text file too.

> Do **not** use the **Generate** button under *Generated access token*. That token (it starts with `sl.`) stops working after about 4 hours.

## Step 4: Get an authorization code

1. Copy this address into your text file:

   ```
   https://www.dropbox.com/oauth2/authorize?client_id=APP_KEY&response_type=code&token_access_type=offline
   ```

2. Replace `APP_KEY` with your app key (nothing else: keep `client_id=` and everything after it).
3. Paste the whole address into your browser's address bar and press Enter.
4. Dropbox asks whether your app may access your Dropbox. Click **Continue**, then **Allow**.
5. Dropbox shows an **access code** in a box. Copy it to your text file right away.

> This code works **only once** and **only for a few minutes**. Go straight on to step 5. If it has expired, just open the address from step 4 again for a new one.

## Step 5: Turn the code into a refresh token

This is the only step that needs a command. You type (or paste) one line and press Enter.

1. In your text file, write this line, all on **one line**:

   ```
   curl.exe https://api.dropbox.com/oauth2/token -d code=ACCESS_CODE -d grant_type=authorization_code -u APP_KEY:APP_SECRET
   ```

2. Replace:
   - `ACCESS_CODE` with the code from step 4,
   - `APP_KEY` with your app key,
   - `APP_SECRET` with your app secret.

   Keep the colon `:` between the key and the secret. No spaces around it, and no `< >` brackets anywhere.

3. Open the command window:
   - **Windows:** press the **Windows key**, type `cmd`, press Enter. (Windows 10 and 11 already have `curl`.)
   - **Mac:** open **Terminal** (Applications → Utilities). On a Mac, write `curl` instead of `curl.exe` at the start of the line.
   - **Linux:** open a terminal and write `curl` instead of `curl.exe`.

4. Paste the line and press **Enter**.

5. You get an answer like this (shortened):

   ```
   {"access_token": "sl.u.AbC…", "token_type": "bearer", "expires_in": 14400,
    "refresh_token": "Xy12AbCdEf…", "scope": "account_info.read files.content.read files.content.write files.metadata.read files.metadata.write", …}
   ```

6. Copy the text after `"refresh_token": `, **without the quotation marks**. That is your **refresh token**. Put it in your text file.

   Also check the `scope` part: it should list `files.content.read` and `files.content.write`. If it only says `account_info.read`, the permissions of step 2 were not submitted: go back to step 2.

**If you get an error instead:**

| The answer says | What to do |
|---|---|
| `invalid_grant` / *code doesn't exist or has expired* | The code from step 4 was used already or is too old. Get a new one (step 4) and run the line again straight away. |
| `invalid_client` | The app key or app secret is wrong. Copy them again from the **Settings** tab. |
| *`'curl.exe' is not recognized`* (Windows) | Your Windows is too old to have curl. Try on another computer, or install curl from [curl.se](https://curl.se/windows/). |
| A red error about `-d` or `Invoke-WebRequest` | You are in PowerShell and typed `curl` instead of `curl.exe`. Use `curl.exe`, or use **cmd** as in point 3. |

You now have the three codes: **app key**, **app secret** and **refresh token**. Keep that text file private: with these codes, anyone could open your Dropbox. Delete the file when you are done (you can always make new codes by repeating steps 4 and 5).

---

## Step 6: Put the codes into KOReader

There are two ways. **Way A** is the easiest: KOReader makes the entry, and you paste the codes on your computer over USB. **Way B** is typing everything on the e-reader.

### Way A: with the USB cable (recommended)

You don't move or copy any file to the e-reader. KOReader makes a file called `cloudstorage.lua`, and you open it straight from the e-reader's drive, change two lines and save it where it is.

**On the e-reader:**

1. Open KOReader's menu → **Tools** → **Aleph sync (Dropbox, WebDAV)** → **Dropbox folder: no folder chosen**. (On some KOReader versions, Aleph sync is under **Tools → More tools**.)
2. The **Cloud storage** list opens. Tap the **+** at the top left. In **Add new server**, choose **Dropbox**.
3. KOReader's **Dropbox server settings** window has four fields. Fill them with anything for now, so KOReader makes the entry:
   - first field, **Name:** `Dropbox`
   - second field, *Dropbox refresh token or long-lived token:* `x`
   - third field, *Dropbox <APP_KEY>:<APP_SECRET>:* `x:x`
   - fourth field, *Start folder:* leave empty
4. Tap **Save** (the entry appears in the list). Close the list.
5. **Exit KOReader completely** (menu → **Exit**). This matters: KOReader saves its settings when it closes and would write the `x` back over your codes.

**On the computer:**

6. Connect the e-reader with the USB cable. It appears as a drive.
7. On the e-reader's drive (not on your computer), open the folder **koreader → settings** and find the file **cloudstorage.lua**. (On a Kindle: `koreader/settings/cloudstorage.lua`. On a Kobo: `.adds/koreader/settings/cloudstorage.lua`.)
8. Open it with **Notepad** (Windows: right-click → Open with → Notepad) or **TextEdit** (Mac). Not Word.
9. You will see something like:

   ```lua
   -- we can read Lua syntax here!
   return {
       ["cs_servers"] = {
           [1] = {
               ["address"] = "x:x",
               ["name"] = "Dropbox",
               ["password"] = "x",
               ["type"] = "dropbox",
               ["url"] = "",
           },
       },
   }
   ```

10. Replace, keeping the quotation marks around each value:
    - in `["address"]`, the `x:x` with `APP_KEY:APP_SECRET` (your two codes with a colon between),
    - in `["password"]`, the `x` with your **refresh token**.

    It should look like `["address"] = "a1b2c3d4e5f6g7h:z9y8x7w6v5u4t3s",` and `["password"] = "Xy12AbCdEf…",`.
11. Press **Save** (Ctrl+S on Windows, Cmd+S on Mac): it saves straight back onto the e-reader. Don't use *Save as*, and don't save a copy on your computer. Close the editor. **Eject** the e-reader safely, unplug it, and start KOReader again.

### Way B: typing on the e-reader

Follow points 1–4 of Way A, but type the real codes into the fields: the **refresh token** in the second field and `APP_KEY:APP_SECRET` (with the colon) in the third. Check every character: one wrong letter and it will not work.

### Check that it works

Open the Dropbox folder list again (**Tools → Aleph sync (Dropbox, WebDAV) → Dropbox folder**) and tap your **Dropbox** entry. With Wi-Fi on, you should see the folders of your Dropbox. 🎉

If you see *"Could not fetch server's content. Please check your configuration or network connection."*, see **Troubleshooting** below.

### The second e-reader

Do step 6 on the other e-reader too, with the **same three codes**. One Dropbox app works for both e-readers.

Shortcut with Way A: if the second e-reader has no other cloud services set up, you can simply copy the finished `cloudstorage.lua` from the first e-reader to the second one's `koreader/settings` folder (with KOReader closed on both).

---

## Step 7: Choose Aleph's Dropbox folder

Aleph keeps its sync files in one Dropbox folder. Both e-readers must use **the same folder**.

1. Easiest: on your computer, in Dropbox, make a new folder, for example **Aleph sync**.
2. On the e-reader: **Tools → Aleph sync (Dropbox, WebDAV) → Dropbox folder**.
3. Tap your **Dropbox** entry, then tap **Aleph sync** to go into it.
4. At the top of the list, **long-press** *"Long-press here to choose current folder"*, and tap **Choose**.
5. Aleph says *"Aleph sync: Dropbox folder chosen."* The menu now shows **Dropbox folder: Dropbox /Aleph sync**, and **Sync is on** is ticked.
6. Do the same on the other e-reader, choosing the **same** folder.

## Step 8: The first sync

On **each** e-reader, once: **Tools → Aleph sync (Dropbox, WebDAV) → Send every book's state now**. Aleph sends where you are in every book, your highlights, notes, bookmarks, status and stars. It may take a while with a big library; it tells you how far it got.

After that, everything is automatic: Aleph syncs when Wi-Fi comes on, when Home opens and after you close a book. You can also tap **Sync** in the **Quick settings** widget on Home, **Sync now** in the reader menu, or **Sync now** in Tools → Aleph sync (Dropbox, WebDAV). See **[Sync two e-readers](Sync-Two-E-Readers)** for what is synced and how.

## Optional: reading statistics

To share KOReader's reading statistics between the two e-readers too: on each e-reader, make sure **Reading statistics → Settings → Enabled** is ticked, then open **Tools → Reading statistics → Settings → Cloud sync**, and choose the same **Dropbox** entry and a folder (Aleph's folder is fine). Aleph then keeps them in sync by itself. If **Cloud sync** is greyed out, see Troubleshooting below.

---

## Troubleshooting

**"Could not fetch server's content. Please check your configuration or network connection."**
Check, in this order:
1. Wi-Fi is on and working on the e-reader.
2. The e-reader's **date and time** are right. A wrong date makes secure connections fail.
3. The permissions of step 2 were **submitted before** you made the code in step 4. To check: run step 5 again with a new code and look at `scope` in the answer. If needed, submit the permissions, then repeat steps 4 and 5 and put the new refresh token in KOReader.
4. The codes have no extra spaces, no `< >` brackets, and the refresh token has no quotation marks of its own inside the `"…"`.
5. The third field is `APP_KEY:APP_SECRET`, with the key first, then a colon, then the secret.
6. You did not use a token that starts with `sl.` (that is the short-lived one; use the `refresh_token`).

**"Cloud sync: not set" is greyed out in Reading statistics, so it cannot be tapped.**
This has nothing to do with how much you have read: KOReader only lets you choose it when two things are on.
1. **Reading statistics are on:** in **Tools → Reading statistics → Settings**, scroll to the top and tick **Enabled**. While it is off, KOReader records no reading time at all.
2. **The Cloud storage plugin is on:** **Tools → More tools → Plugin management**, tick **Cloud storage**, then restart KOReader.

Then tap **Cloud sync**, choose your **Dropbox** entry and a folder (Aleph's folder is fine). Do the same on the other e-reader.

**Aleph sync says "no folder chosen" or Sync is off.**
Aleph's own sync is set separately from the reading statistics: **Tools → Aleph sync (Dropbox, WebDAV) → Dropbox folder**, choose the folder (step 7), then **Send every book's state now** once on each e-reader (step 8).

**My codes went back to `x` after editing `cloudstorage.lua`.**
KOReader was still running and saved over the file when it closed. Exit KOReader *before* connecting USB, then edit the file again.

**"Aleph sync works with Dropbox only. Choose a Dropbox folder."**
You chose an entry of another type (WebDAV, FTP). Choose the Dropbox one.

**It worked, and weeks later stopped.**
The refresh token does not expire, but it stops working if you delete the app at dropbox.com/developers, change its permissions, or disconnect it under Dropbox **Settings → Connected apps**. Make a new refresh token (steps 4 and 5) and put it in KOReader on both e-readers.

**The other e-reader's changes do not show up.**
Both e-readers must use the **same** Dropbox account and the **same** folder: check **Tools → Aleph sync (Dropbox, WebDAV) → Sync status** on each.

**Keep your codes private.** Don't post screenshots of the Cloud storage settings or of `cloudstorage.lua`. If you shared them by mistake, go to dropbox.com/developers, open your app, and in **Settings** click **Regenerate** next to the app secret (then redo steps 4–6).
