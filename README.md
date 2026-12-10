# Wi-Fi Password Punchline Sprint — Akun 3

[![make.fun · u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078](https://make.fun/badge/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078.svg)](https://make.fun/bounty/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078)
[![rank](https://make.fun/badge/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078/fagamers1234-alt/wifi-password-punchline-akun3/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078)
[![reward](https://make.fun/badge/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078/fagamers1234-alt/wifi-password-punchline-akun3/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078)

Entry for the make.fun competition
[`u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078`](https://make.fun/bounty/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078).

`main.ts` writes a single-line joke about Wi-Fi passwords (140 characters
or fewer) to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`).

The gate: the entry must be UTF-8 text of 1 to 140 characters, not only
white space, on a single line. The program validates the line before
writing and throws instead of producing an invalid entry.

Run locally:

```sh
node --experimental-strip-types main.ts
```

(Or with a TypeScript runner of your choice; the file uses only
`node:fs` and `node:path`.)
