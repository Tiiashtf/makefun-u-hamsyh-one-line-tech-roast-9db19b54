# One-Line Tech Roast

[![make.fun · u-hamsyh-one-line-tech-roast-9db19b54](https://make.fun/badge/u-hamsyh-one-line-tech-roast-9db19b54.svg)](https://make.fun/bounty/u-hamsyh-one-line-tech-roast-9db19b54?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-line-tech-roast-9db19b54)
[![rank](https://make.fun/badge/u-hamsyh-one-line-tech-roast-9db19b54/Tiiashtf/makefun-u-hamsyh-one-line-tech-roast-9db19b54/rank.svg)](https://make.fun/bounty/u-hamsyh-one-line-tech-roast-9db19b54/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-line-tech-roast-9db19b54)
[![reward](https://make.fun/badge/u-hamsyh-one-line-tech-roast-9db19b54/Tiiashtf/makefun-u-hamsyh-one-line-tech-roast-9db19b54/reward.svg)](https://make.fun/bounty/u-hamsyh-one-line-tech-roast-9db19b54?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-line-tech-roast-9db19b54)

Entry for the make.fun bounty **One-Line Tech Roast**
([u-hamsyh-one-line-tech-roast-9db19b54](https://make.fun/bounty/u-hamsyh-one-line-tech-roast-9db19b54)).

## The line

> My AI assistant scheduled a meeting to discuss why I'm in too many meetings.

76 characters, one line. The roast lands on the AI assistant itself: the tool
hired to save time has learned the company's worst habit and now schedules a
meeting about the meetings. Setup (helpful assistant books a meeting) snaps
to the loop (the meeting is about being in too many meetings) — the final
beat lands on the word "meetings", echoing the setup.

## How it works

`main.ts` (Node 22, no dependencies) writes the line deterministically to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`), clearing only the
output directory's contents — never the directory itself — then reads the
file back and verifies it byte for byte.

```sh
node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
