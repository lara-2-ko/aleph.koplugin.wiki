# X-Ray

Aleph's own X-Ray lists the **people, places and other names** in the book you are reading, and where each was mentioned **up to the page you are on**. It never shows anything from pages you haven't read unless you ask it to.

It works with books KOReader lays out itself (EPUB, FB2, MOBI and the like), not with PDFs or comics.

## Turning it on
**Menu → Settings → X-Ray**. It is off by default; while off, nothing of it is loaded.

## First use in a book
1. In the book, open the reader menu → **This book → X-Ray → Find names in this book**.
2. The book is read once in the background. This takes a minute or two, and you can keep reading.
3. A note says when it is done.

Nothing is sent anywhere: names are found from capital letters in the text.

## Opening X-Ray
- the **X-Ray** row in the reader menu's **This book**;
- the **X-Ray** button after selecting a word;
- the gesture **Aleph: X-Ray**;
- a tap on an underlined name (see *Underline names* below).

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/xray-names.png" alt="X-Ray: names so far" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/xray-story.png" alt="Story: a chapter summary" width="280"></td></tr><tr><td align="center">X-Ray: names so far</td><td align="center">Story: a chapter summary</td></tr></table>

## A name's card
- other spellings of the name;
- how many times it has been mentioned so far;
- **Where it comes up** (new in 1.3.0): a bar for each chapter you have read, showing how often the name appears there, with the chapter where it was **first seen**, the one with the **most mentions** and the **latest**;
- **Often with** (new in 1.3.0): the names mentioned most often near it. Tap one to open its card;
- each mention with its page, chapter and the words around it. Tap a mention to go there; **Go to most recent page** at the foot of the page brings you back.

**Not a name** hides a wrong entry.

<table><tr><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/xray-name-card.png" alt="A name's card" width="280"></td><td><img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/xray-name-card-2.png" alt="Where it comes up and Often with" width="280"></td></tr><tr><td align="center">A main character's card</td><td align="center">Where it comes up · Often with</td></tr></table>

Like the rest of X-Ray, all of this counts only the pages you have read, unless **Show the whole book** is on.

## Options (Settings → X-Ray)

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/settings-xray.png" alt="Settings → X-Ray" width="300">

| Option | What it does | Default |
|---|---|---|
| **Underline names** | A thin line under each name on the page. This is the only part that works as pages turn; turn it off if page turns feel slower. | Off |
| **Show the whole book** | Also lists names and mentions from pages you haven't read. | Off |
| **Offer a recap after a break** | 1 week, 2 weeks, 1 month or Never. | 2 weeks |
| **AI provider, key and model** | For the AI features below. | Not set |
| **Detailed descriptions** | Longer descriptions of the main characters (see below). Uses several times more of your AI allowance. | Off |

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/xray-underline.png" alt="Names underlined on the page" width="300">

*Underline names: tap an underlined name to open its card.*

## AI features (optional, with your own key)
Add a key for **Claude, OpenAI, Gemini** or another OpenAI-style service in **Settings → X-Ray**. The key is stored as typed in KOReader's settings file.

- **Describe with AI:** in a book's X-Ray. Sends the title, author, how far you are, and two short excerpts per name from pages already read. It adds what each name is, plus **People / Places / Other** filters. Ask again later in the book to update it.
- **Detailed descriptions** (new in 1.3.0, **Settings → X-Ray**): the main characters get three or four sentences instead of one or two, written from longer passages around their mentions (the first, the busiest chapter's and the latest) and from the chapter summaries of **Story**, if you have them. Still only from pages you have read. Turn it on only if your AI plan allows more use: it sends several times more text.
- **Story** tab → **Update the story:** sends the text of the chapters you have read, and nothing past your page. You get a short summary of each chapter and **"the story so far"**. It runs in the background. Later updates send only what you have read since. Tap a chapter to read its summary whole; the **‹ ›** buttons beside **The story** and **Go to chapter** (or a sideways swipe) move to the summaries before and after it.
- **The book before:** for a book in a series (not the first). If the previous book is in your library and has its own Story on this device, the recap is written from that. Otherwise the AI is asked what it knows from the title alone, and the answer is marked as such, since it can be wrong.
- **Recap after a break:** when you open a book you haven't read for a while, or one marked On hold, Aleph asks once whether you want the story so far. Nothing is sent unless you say yes.

## Getting an AI key
The names, cards and underlines need no key. Only the AI features above need one, and Aleph does not provide it: you make a key in your own account with a provider, and that provider bills you (or gives you a free allowance). A chat subscription such as **ChatGPT Plus** or **Claude Pro** does **not** include a key: keys come from the provider's developer site, which is billed separately.

| Provider | Where to make the key | Cost | The key starts with |
|---|---|---|---|
| **Gemini** (Google) | [aistudio.google.com](https://aistudio.google.com) → **Get API key** → **Create API key** | Has a free allowance, enough to try X-Ray | `AIza` |
| **Claude** (Anthropic) | [console.anthropic.com](https://console.anthropic.com) → **API keys** → **Create key** | Buy a few dollars of credit first (**Billing**) | `sk-ant-` |
| **OpenAI** | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) → **Create new secret key** | Buy a few dollars of credit first (**Billing**) | `sk-` |
| **Other** | Any service that speaks OpenAI's chat format, such as [OpenRouter](https://openrouter.ai/keys) or a model running on your own computer (LM Studio, Ollama) | Depends on the service | Depends |

Then on the e-reader:
1. **Settings → X-Ray**: choose the provider (**Claude / OpenAI / Gemini / Other**).
2. **Key**: type the key exactly as shown (capitals count, no spaces). Afterwards the row shows **Saved · ends in …** with its last four characters, so you can check them against the key on the website.
3. **Model**: leave it as it is. Change it only if the provider says the model does not exist (providers rename their models; their website lists the current names).
4. For **Other** only: also fill in **Address** (for example `https://openrouter.ai/api/v1/chat/completions`) and **Model** (a name from the service's list).
5. Connect to Wi-Fi, open a book, run **Find names in this book** once, then tap **Describe with AI** in its X-Ray.

Tip: keys are long. Copy the key from the website into a note so you can read it while typing it on the e-reader, and delete the note afterwards. Never share the key: anyone who has it can spend your allowance.

## If nothing happens
- **X-Ray is on** in **Settings → X-Ray**.
- **The book has been read once:** in the book, **This book → X-Ray → Find names in this book**, then wait for the note that says it is done. Until then X-Ray has no names to show.
- **The book is an EPUB, FB2, MOBI or similar**, not a PDF or comic.
- **For the AI features:** a key is saved, Wi-Fi is on, and the provider account has credit or a free allowance left. If the answer is an error, it usually names the cause: a wrong key (type it again), no credit (add some on the provider's site), or an unknown model (use the provider's current model name).
- The separate **X-Ray plugin** is a different thing: turning it on does not turn on Aleph's X-Ray, and the other way round.

## Good to know
- The name finder is simple: it misses some names and lists a few words that aren't names. Use **Not a name** for those.
- X-Ray's files (`aleph_xray*.lua`) sit in the book's settings folder, next to its highlights.
- Not the same as the separate **X-Ray plugin**. If that plugin is installed, its tools also appear in the reader menu.
