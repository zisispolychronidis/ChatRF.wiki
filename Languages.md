# 🌍ChatRF Localization

Everything ChatRF says through Piper is stored in JSON files, one per language. The files are stored in `locales/`.

| File | What it is |
|------|------------|
| `en.json` | English. Always loaded, and used for any key a language has not translated yet. |
| `el.json` | Greek (the default). |
| `<code>.json` | Your language, e.g. `de.json`, `it.json`, `pt_BR.json`. |
| `<code>.<name>.json` | Optional extra file merged on top of `<code>.json`. Use it for a third-party module's strings or for local changes that you do not want overwritten by updates. |
| `check_locale.py` | Compares a language with English and lists what is missing or wrong. |

## Choosing a language

`config/settings/config.ini`:

```ini
[General]
language = en
```

Without this setting ChatRF speaks Greek, as it always has. Restart ChatRF after changing it.

Also point `[Piper] model_path` at a voice for that language. If the voice and the language do not match, ChatRF logs a warning at startup.

## Adding a language

1. Copy `en.json` to `<code>.json`.
2. Set `"_meta": {"name": "..."}` to the name of your language, written in that language.
3. Translate the values. Do not change the keys.
4. Run `python locales/check_locale.py <code>` until it reports the language as complete.

Rules for translators:

- Keep `{placeholders}` exactly as they are. They are filled in at runtime (`{city}`, `{temp}`, ...). You may move them around in the sentence.
- Write what Piper should *say*. Spell things out where the voice would otherwise misread them.
- `time.hours` must have 12 entries (twelve, one, two, ... eleven) and `time.months` 12 entries.
- `phonetic` is the phonetic alphabet, used to spell callsigns out loud (one word per letter).
- `time.clock_exact`, `time.clock_minutes` and `time.minute_under_ten` build the spoken time. Reorder them to fit your grammar.
- Plural entries look like `{"one": "... {count} second.", "other": "... {count} seconds."}`. Only `zero`, `one` and `other` are supported; `one` is used when the count is exactly 1.
- Keys you leave out are spoken in English, so a partial translation is safe.

Optional `_meta` settings, only needed when the default (the first part of the file name, e.g. `de` for `de_AT`) is wrong:

```json
"_meta": {
  "name": "Deutsch",
  "whisper_language": "de",
  "openweather_lang": "de"
}
```

## Data files

`data/databases/fun_facts.txt` is used unless a language-specific copy exists next to it. For English that is `fun_facts.en.txt`; for your language add `fun_facts.<code>.txt`, one fact per line.

## Not translated

Only text spoken through Piper is localized. Log messages, the AI system prompt (`config/prompts/system_prompt.txt`), pre-recorded audio files, and the words ChatRF listens for (spelled-out callsigns, "clear history", ...) are unchanged.
