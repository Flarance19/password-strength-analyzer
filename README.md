# Password Strength Analyzer

A lightweight, client-side tool that evaluates the strength of passwords in real time — no server, no data sent anywhere. Built with vanilla HTML, CSS, and JavaScript.

---

## Features

- **Live strength meter** — scores your password from 1 (Very Weak) to 5 (Very Strong) as you type
- **Crack-time estimate** — calculates how long it would take a GPU-speed attacker (10 billion guesses/sec) to brute-force your password
- **8-point checklist** — instantly checks for length, uppercase, lowercase, numbers, special characters, repeated characters, keyboard patterns, and common passwords
- **Entropy display** — shows character pool size and entropy in bits, the true measure of password randomness
- **Tailored suggestions** — gives specific, actionable advice based on what your password is actually missing
- **Stronger alternatives** — generates three ready-to-use alternatives on every keystroke:
  - Passphrase (memorable word combination)
  - Random 16-character (maximum entropy)
  - Pronounceable (easier to recall)
- **Click-to-copy** — copy any suggested password to clipboard in one click
- **Dark mode support** — automatically adapts to your system theme
- **Zero dependencies** — no frameworks, no npm, no build step required

---

## Security concepts covered

| Concept | What the tool demonstrates |
|---|---|
| Entropy | Bits of randomness = `length × log₂(character pool)` |
| Brute force | Time to crack scales exponentially with entropy |
| Dictionary attacks | Common passwords are flagged and scored lower |
| Character pool | Mixing lowercase + uppercase + digits + symbols multiplies search space |
| Pattern weaknesses | Keyboard walks (qwerty, 123) and repeated chars reduce real entropy |

---

## Project structure

```
password-strength-analyzer/
├── index.html      ← entire app (HTML + CSS + JS in one file)
└── README.md       ← this file
```

---

## How to run

No installation needed. Just open the file:

```bash
# Option 1 — double-click index.html in your file manager

# Option 2 — open from terminal (macOS)
open index.html

# Option 3 — open from terminal (Linux)
xdg-open index.html

# Option 4 — open from terminal (Windows)
start index.html

# Option 5 — serve locally with Python
python -m http.server 8000
# then visit http://localhost:8000
```

---

## Live demo

Hosted via GitHub Pages: [https://your-username.github.io/password-strength-analyzer](https://your-username.github.io/password-strength-analyzer)

> Replace `your-username` with your actual GitHub username after deploying.

---

## How the scoring works

| Score | Label | Criteria |
|---|---|---|
| 1 | Very Weak | Less than 8 chars or a known common password |
| 2 | Weak | 8+ chars, minimal variety |
| 3 | Fair | Meets 3 of 5 complexity checks |
| 4 | Strong | Meets 4 of 5 complexity checks |
| 5 | Very Strong | 12+ chars, all character types present |

Penalties apply for: repeated characters (`aaa`), keyboard patterns (`qwerty`, `123`), and appearing in the common-password blocklist.

---

## Privacy

All analysis happens entirely in your browser. No password is ever sent to a server, stored, or logged anywhere.

---

## Built with

- HTML5 / CSS3 / Vanilla JavaScript
- [Tabler Icons](https://tabler.io/icons) (webfont, MIT license)

---

## License

MIT — free to use, modify, and distribute.
"# password-strength-analyzer" 
