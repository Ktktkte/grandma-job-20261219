# Explain Your Job to Grandma in One Line

[![make.fun bounty](https://make.fun/badge/u-namduong-dev1809-explain-your-job-to-grandma-in-one-0f0c5fa9.svg)](https://make.fun/bounty/u-namduong-dev1809-explain-your-job-to-grandma-in-one-0f0c5fa9)
[![rank](https://make.fun/badge/u-namduong-dev1809-explain-your-job-to-grandma-in-one-0f0c5fa9/Ktktkte/grandma-job-20261219/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-explain-your-job-to-grandma-in-one-0f0c5fa9)
[![reward](https://make.fun/badge/u-namduong-dev1809-explain-your-job-to-grandma-in-one-0f0c5fa9/Ktktkte/grandma-job-20261219/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-explain-your-job-to-grandma-in-one-0f0c5fa9)

Bounty: https://make.fun/bounty/u-namduong-dev1809-explain-your-job-to-grandma-in-one-0f0c5fa9

A one-sentence entry explaining a modern job to Grandma in plain words,
with a kitchen-table comparison she can picture at a glance. The job is
named up front, the parrot does the explaining, and the punchline lands
on the part everyone who has met an AI recognises.

> I'm an AI trainer, Grandma: I teach a very clever parrot to answer politely, then apologize when it confidently invents nonsense.

## Run

```sh
node main.ts
```

This writes `entry.txt` (the line above plus a trailing newline, UTF-8)
into `$MAKEFUN_OUTPUT_DIR`, defaulting to `/output` when the variable is
not set:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/grandma-out node main.ts
cat /tmp/grandma-out/entry.txt
```

No dependencies; Node.js built-ins only (`node:fs`, `node:path`).

## License

MIT — see [LICENSE](LICENSE).
