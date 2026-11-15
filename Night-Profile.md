# Night profile

When you switch on KOReader's **night mode** (white text on black), the night profile also:

- changes the front light to a **dimmer, warmer night light**, and
- makes book text **a little bolder**, so thin light letters on black stay crisp.

When you switch night mode off, **your day light comes back** as it was.

## Turning it on
**Menu → Settings → Home → Night profile**, then switch **Night profile** on.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/night-profile.png" alt="Night profile settings" width="300">

## Settings
| Setting | What it does | Default |
|---|---|---|
| **Change the light** | Use the night light below. If your light is off, it stays off. | On |
| **Night brightness** | Front light level at night. | 15% |
| **Night warmth** | Warm light at night (only on devices with warm light). | 70 |
| **Use the light as it is now** | Takes the brightness and warmth you have right now as the night ones. Handy: set the light by hand first, then tap this. | — |
| **Remember changes made at night** | If you change the light while night mode is on, that becomes the night light next time. | On |
| **Bolder text at night** | Off, or three levels. Works for books KOReader lays out itself (EPUB, FB2, MOBI and the like), not PDFs or comics. | Medium |

## By the clock
**Turn night mode on by itself**: night mode switches on at the first time (**From**) and off at the second (**To**), in 15-minute steps. Default: 21:00 to 07:00.

If you switch night mode by hand in between, it stays the way you set it until the next change time.

It follows the device's clock. If the change time passes while the device is asleep, night mode is set as soon as it wakes.

## Using the 2-night-profile.lua patch?
Aleph's night profile does the same job, with more options. While the patch is in `koreader/patches`, Aleph's profile stays off and the page says so. To switch:

1. Delete `2-night-profile.lua` from `koreader/patches`.
2. Restart KOReader.
3. Turn on Settings → Home → Night profile.
