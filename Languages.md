# Languages

Aleph follows **KOReader's language**: KOReader's **Settings → Language**, then restart KOReader.

Aleph is translated into:

- **English**
- **Brazilian Portuguese** (Portuguese from Portugal uses it too)
- **Spanish** (every kind of Spanish uses it)
- **French** (new in 1.3.0; French from Canada, Belgium or Switzerland uses it too)
- **Italian** (new in 1.3.0)
- **Russian** (new in 1.4.0)

Dates (month and day names) follow the language too. Where KOReader already has a translation of a word, Aleph uses KOReader's, so the two read alike.

**Not translated on purpose:** the legal notices in About, and the Literary clock's quotes, which come from English books.

## Something reads oddly?
[Open an issue](https://github.com/lara-2-ko/aleph.koplugin/issues) with the screen and the words, or a screenshot. Some labels may be cut short on small screens, because these languages run longer than English.

## Adding a language
1. Copy `l10n/aleph.pot` from the plugin to `l10n/<code>/aleph.po`, where `<code>` is the language's folder name in KOReader's own `l10n` folder (for example `de` or `nl`).
2. Fill in each `msgstr` line. Programs such as Poedit open these files.
3. Share it in an issue and it can be included in Aleph.
