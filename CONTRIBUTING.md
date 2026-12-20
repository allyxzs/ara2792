# Contributing to ARA 2792 — Wildlife Chronicler · Turtles

## Principles
- **Local-first:** `index.html` works offline; chronicle entries stay on the device, with no tracking or external requests.
- **Truthful chronicle:** separate observation from interpretation; never invent turtle behaviour or reveal exact nest sites.
- **i18n parity:** EN, pt-BR and es must remain equivalent across READMEs, guide and scenarios.

## Development
Open `index.html`, then run:

```sh
node tests/run.mjs
```

Document new chronicle fields in `docs/guide.md` in all three languages and add a scenario when storytelling behaviour changes.
