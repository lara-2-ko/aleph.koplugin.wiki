# Goodreads cookie extension

**Aleph Goodreads cookie** is a small browser extension. It sends your goodreads.com sign-in from your computer's browser to Aleph on your e-reader, through Aleph's **Goodreads sign-in** screen.

Use it to sign in the first time, and whenever the sign-in expires (**Settings → Library → Goodreads sign-in** says **Not signed in**).

You need:

- Aleph 1.3.0 or newer (Goodreads is built in; no other plugin needed). With Aleph 1.2, the [Goodreads plugin by advokatb](https://github.com/advokatb/goodreads.koplugin/releases) was needed;
- a computer **signed in to goodreads.com**, on **the same network** as the e-reader.

Download it from the [Releases page](https://github.com/lara-2-ko/aleph.koplugin/releases).

**Aleph 1.4.10 and newer need extension 1.1.0.** Aleph refuses 1.0.x and says to update it: remove the old one from the browser and install 1.1.0 as below.

## Install: Chrome, Edge, Brave, Vivaldi
1. Download `aleph-goodreads-cookie-1.1.0-chrome.zip` and unzip it somewhere it can stay. The browser loads it from there.
2. Open `chrome://extensions` (in Edge: `edge://extensions`).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and choose the **aleph-goodreads-cookie** folder (the one with `manifest.json` inside).
5. Optional: pin it (puzzle-piece icon → pin).

The browser may mention an unknown key, `browser_specific_settings`. It is for Firefox; ignore it.

## Install: Firefox (140 or newer)
- **If the release has a signed `.xpi`** (`aleph-goodreads-cookie-1.1.0.xpi`; the 1.5.0 release has it): download it, then drag it onto a Firefox window (or open it from the Downloads list). Click **Add**.
- **Otherwise:** you can try it for one session. Go to `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on…** and choose `manifest.json` from the unzipped Firefox zip. It is gone when Firefox restarts.

## Using it
1. In the browser, be signed in to **goodreads.com**.
2. On the e-reader: **Aleph → Menu → Settings → Library → Goodreads sign-in**. It shows an **address** (like `192.168.1.23:8769`) and a **four-digit code**. Keep that screen open.
3. On the computer, click the extension's icon. A tab opens. Enter the address and the code, then press **Send**.
4. The first time, the browser asks permission to read goodreads.com cookies and to reach the e-reader's address. Allow it.
5. **"Sent."** in the extension means it worked. The e-reader says **"Cookie received and saved. Goodreads is signed in again."**, and the sign-in row says **Signed in**.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/goodreads-sign-in.png" alt="The Goodreads sign-in screen (address and code blurred)" width="300">

## Privacy and safety
- The extension reads only the cookies your browser keeps for `www.goodreads.com`, and sends them only to the address you type.
- The e-reader listens only while that screen is open: for at most **10 minutes**, until a cookie arrives, or until **five wrong codes**.
- On a Kindle, the screen opens the firewall for port 8769 and closes it again.
- Since 1.1.0 the cookies cross your local network **encrypted with the four-digit code**, so someone else on the Wi-Fi cannot read them. Keep the code to yourself, and still prefer your home or another network you trust.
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
