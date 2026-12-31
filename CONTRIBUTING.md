# Contributing

Thank you for helping. You don't need to code to contribute: reporting a wrong or outdated point is just as useful.

## Report a problem

Open an issue with the paper, the chapter, what is wrong, and a source such as the ICAI study material or an ICAI announcement. Don't attach your backup file, because it contains your study history and notes.

## Change the content

Everything is in `index.html`:

- `CH`: chapters, as `[name, priority, hint, permanent ID]`
- `RECALL`: recall cards
- `BANK`: revision cards
- `CHECKS`: checklists

Never change or reuse a chapter ID. Saved progress is attached to it.

Write content in your own words. Don't paste text from ICAI publications, coaching notes or books.

## Change the code

1. Fork the repository and create a branch.
2. Edit `index.html` and open it in a browser to test. There is no build step.
3. Check it at phone width, in light and dark themes, and with existing saved data.
4. If you change the shape of saved data, raise `DATA_VERSION` and add a step to `MIGRATIONS`.
5. Open a pull request that says what changed and why.
