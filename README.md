# Hash Patcher

A one-screen demo for talks and workshops: **how long does a stolen MD5 hash protect your password?**

Pick or type a password, see its MD5 hash, see how long a guessing attacker would need, then press **Crack** to watch a precomputed hash table try to reverse it. The built-in examples climb from `password` to a six-word passphrase, so the room can see where protection actually comes from.

It is one HTML file plus one vendored library. No server, no build step, no internet connection needed.

## Run it

Open `index.html` in any current browser. Keep the `vendor/` folder next to it: it holds the password-strength library, which is why the page works offline.

## Present it

1. Open the page on the machine driving the projector and press **Full screen** (top right). Use the button rather than F11: it also stops the laptop dimming or sleeping while you talk, where the browser supports that. `Esc` exits.
2. The layout scales like a slide on any 16:9-or-wider screen and never scrolls. Type is sized for the back of the room, and everything is visible at once, so there are no panels to open mid-talk.
3. In full screen, the cursor, the footer hints and the Full screen button fade after 3 seconds of no input. Move the mouse or press a key to bring them back.

| Key | What it does |
| --- | --- |
| `Enter` | Crack the current password |
| `PageDown` | Walk the demo forward: load an example, crack it, load the next one, and so on. This is what a presentation clicker sends. Ignored while a scan is running. |
| `PageUp` | Previous example (wraps around) |

You can also click the numbered chips, or type anything you like. If you have typed your own text and not cracked it yet, `PageDown` cracks it before moving on.

### On a phone or tablet

Portrait screens, and phones held sideways, get one scrolling column instead of the slide layout. Tap an example, scroll to **Attack the hash** and tap **Crack**. The keyboard only opens when you tap the password box yourself, and its Go key runs the attack and scrolls to the result. Where the browser offers no full-screen API for web pages (iPhones, for example) the Full screen button is hidden.

## The examples

All times are at 10 billion guesses per second (see below).

| Chip | Password | Verdict | Time to crack | Table attack |
| --- | --- | --- | --- | --- |
| 1 Basic | `password` | Very weak | under 1 second | Cracked, entry 1 |
| 2 Complex | `P@ssw0rd` | Very weak | under 1 second | Cracked, entry 446 |
| 3 words | `cobalt giraffe lantern` | Weak | 30 seconds | Not in the table, but still weak |
| 4 words | `… velvet` added | Fair | 2 days | Not in the table, but still weak |
| 5 words | `… anchor` added | Good | 79 years | Survived |
| 6 words | `… pencil` added | Strong | 480,000 years | Survived |

Edit the `PRESETS` array in `index.html` to use your own.

## Speaker notes

- **The story.** `password` and `P@ssw0rd` fall instantly, because letter-for-symbol swaps are already in every cracking list. Three random words are *not* in the table, yet still take only about 30 seconds against a fast hash. Length is what buys time, and the figure grows with every word.
- **The real lesson is MD5.** MD5 is built to be fast, so guesses are nearly free. Store passwords with a slow, salted password hash (bcrypt, scrypt or Argon2) and every guess costs milliseconds instead of nanoseconds. A unique salt per user also defeats precomputed tables like the one on screen, though it does not stop guessing.
- **The scan is a replay.** The lookup is a single hash-map read and takes under a millisecond (the result line shows it). The terminal replays the same scan in table order at a fixed pace, about 2.6 seconds for the whole table, so it looks the same every time. It is labelled "slowed for display".
- **Not a rainbow table.** A true rainbow table is a space-saving structure built from hash chains. This is a plain precomputed table of password → hash, so the page calls it a "precomputed hash lookup".
- **Colours.** Red means cracked, green means it survived, amber means it was not in the table but is still weak.

## How the estimate works

- The time is [zxcvbn](https://github.com/dropbox/zxcvbn)'s guess count divided by 10 billion guesses per second, zxcvbn's own "offline, fast hashing" scenario. A single high-end GPU can do more than that against MD5, so a well-resourced attacker may be faster than the page shows.
- The verdict is derived from that time, so the label always agrees with the number: under 1 second is Very weak, under 1 day Weak, under 1 year Fair, under 100 years Good, and 100 years or more Strong.
- zxcvbn charges for every space in a passphrase, which a real attacker would not need to guess. The page therefore scores the text as typed and again with spaces, dashes, underscores, dots, commas, semicolons and colons removed, and shows the lower figure.
- When zxcvbn finds no pattern it assumes a ten-symbol brute-force alphabet, so a truly random string such as `x7#Qp2!m` looks weaker than it really is. That is the safe direction for human-made passwords, and the page says so when it happens.
- Input is capped at 60 characters, because zxcvbn slows down sharply on long text.
- The MD5 is computed over the UTF-8 bytes of the text, so accented, non-Latin and emoji passwords match `md5sum` and CrackStation.

## Privacy

Everything runs in the browser and nothing is sent anywhere. The one exception is the **CrackStation** button: it copies the hash to the clipboard and opens crackstation.net in a new tab, which needs the internet. Use made-up passwords on stage, never a real one.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole app: markup, styles, script, a hand-written MD5 and the 696-entry password list (`COMMON_PASSWORDS`). |
| `vendor/zxcvbn.js` | [zxcvbn](https://github.com/dropbox/zxcvbn) 4.4.2 by Dropbox, MIT licence, an unmodified copy of `dist/zxcvbn.js` from the npm package (sha256 `f42c651f40506acb6b662490f338dd47a5951d3312039c4ab8fe5090484f351a`). It ends with a source-map comment, and no map is shipped. |
| `vendor/LICENSE-zxcvbn.txt` | Its licence. |

## Deploy (GitHub Pages)

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Source: **Deploy from a branch** → `main` / `(root)`.
4. Save. Your site will be at `https://<user>.github.io/<repo>/`.

Keep `vendor/` in the repo: the page loads zxcvbn from it.
