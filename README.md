# Password Strength Analyzer

A single-file, client-side tool that evaluates password strength in real time — no backend, no network calls, nothing ever leaves the browser.

**[Live demo](#)** — replace with your GitHub Pages link after enabling it in repo settings.

## Features

- **Live strength meter** — scores length, character complexity, and uniqueness as you type
- **Breach & pattern detection** — flags common/breached passwords, keyboard walks (`qwerty`, `asdf`), sequential runs, and repeated characters
- **Stronger alternatives** — generates a random 16-character password and a memorable passphrase, both using `crypto.getRandomValues`, with one-click copy
- **Reuse check (optional)** — add previous passwords in-session to see if a new one repeats or closely resembles them; stored in memory only, cleared on tab close

## Running locally

No install required.

```bash
git clone https://github.com/YOUR_USERNAME/password-strength-analyzer.git
cd password-strength-analyzer
open index.html   # or just double-click the file
```

## Tech

Vanilla HTML, CSS, and JavaScript — no frameworks, no dependencies, no build step.

## Privacy

All analysis happens locally in your browser. No password is transmitted, logged, or stored beyond the current tab session.

## License

MIT
