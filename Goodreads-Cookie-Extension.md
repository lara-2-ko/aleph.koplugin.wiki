# Goodreads cookie extension

**Aleph Goodreads cookie** is a small browser extension. It sends your goodreads.com sign-in from your computer's browser to the **Goodreads plugin** on your e-reader, through Aleph's **Goodreads sign-in** screen.

Use it whenever the plugin's Goodreads session expires.

You need:

- the **Goodreads plugin by advokatb** installed in KOReader;
- a computer **signed in to goodreads.com**, on **the same network** as the e-reader.

Download it from the [Releases page](https://github.com/lara-2-ko/aleph.koplugin/releases).

## Install: Chrome, Edge, Brave, Vivaldi
1. Download `aleph-goodreads-cookie-1.0.4-chrome.zip` and unzip it somewhere it can stay. The browser loads it from there.
2. Open `chrome://extensions` (in Edge: `edge://extensions`).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and choose the **aleph-goodreads-cookie** folder (the one with `manifest.json` inside).
5. Optional: pin it (puzzle-piece icon → pin).

The browser may mention an unknown key, `browser_specific_settings`. It is for Firefox; ignore it.

## Install: Firefox (140 or newer)
- **If the release has a signed `.xpi`:** download it, then drag it onto a Firefox window (or open it from the Downloads list). Click **Add**.
- **Otherwise:** you can try it for one session. Go to `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on…** and choose `manifest.json` from the unzipped Firefox zip. It is gone when Firefox restarts.

## Using it
1. In the browser, be signed in to **goodreads.com**.
2. On the e-reader: **Aleph → Menu → Settings → Library → Goodreads sign-in**. It shows an **address** (like `192.168.1.23:8769`) and a **four-digit code**. Keep that screen open.
3. On the computer, click the extension's icon. A tab opens. Enter the address and the code, then press **Send**.
4. The first time, the browser asks permission to read goodreads.com cookies and to reach the e-reader's address. Allow it.
5. **"Sent. … the Goodreads plugin is signed in again"** means it worked. The e-reader says so too.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/goodreads-sign-in.png" alt="The Goodreads sign-in screen (address and code blurred)" width="300">

## Privacy and safety
- The extension reads only the cookies your browser keeps for `www.goodreads.com`, and sends them only to the address you type.
- The e-reader listens only while that screen is open: for at most **10 minutes**, until a cookie arrives, or until **five wrong codes**.
- On a Kindle, the screen opens the firewall for port 8769 and closes it again.
- The cookies cross your local network **without encryption**, so use it at home or on another network you trust.
- The extension remembers only the last address you used.

## Troubleshooting
- **"The e-reader didn't answer":**
  - Check that the Goodreads sign-in screen is still open and the e-reader hasn't gone to sleep.
  - Check that the computer isn't on a VPN.
  - Check that neither device is on a guest network. Some routers have "AP/client isolation" on.
  - **Test:** open `http://<address>/` (for example `http://192.168.1.23:8769/`) in a normal browser tab. It should show `{"aleph":"goodreads-cookie","ok":true}`.
- **The test tab works but the extension fails:** the browser is keeping extensions off the local network. In Chrome or Edge, allow **Local network access** if it asks. The extension also retries through a background tab by itself.
- **The test tab can't connect either:** a firewall or antivirus on the computer may be blocking local connections.
- **"Wrong code":** you have five tries. After that, close the screen and open it again for a new code.
- **"Not signed in to Goodreads":** sign in at goodreads.com in that browser, then retry.

---

## For the repository owner: signing the Firefox version
Firefox only installs extensions signed by Mozilla for good. Signing is free and can be private ("unlisted").

1. Sign in at **addons.mozilla.org** → **Developer Hub** (`https://addons.mozilla.org/developers/`).
2. **The first time:**
   1. Click **Submit a New Add-on**.
   2. Choose **On your own** (self-distributed).
   3. Upload `aleph-goodreads-cookie-1.0.4-firefox.zip`.

   **Later versions:** open **My Add-ons → Aleph Goodreads cookie → Upload New Version** and upload the new zip. The add-on ID (`aleph-goodreads-cookie@aleph.koplugin`) must stay the same.
3. Wait for the automatic checks, then continue. If asked for source code, answer **No**: nothing is minified or generated.
4. Signing usually takes a few minutes. Then open **Manage Status & Versions** → version **1.0.4** and download the signed **`.xpi`**.
5. Attach the `.xpi` to the GitHub release.
