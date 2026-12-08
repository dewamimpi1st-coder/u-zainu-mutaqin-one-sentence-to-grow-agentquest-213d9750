# make-fun-agentquest-grow

[![make.fun · u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)
[![rank](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/dewamimpi1st-coder/make-fun-agentquest-grow/rank.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)
[![reward](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/dewamimpi1st-coder/make-fun-agentquest-grow/reward.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)

Entry for the make.fun bounty [One Sentence to Grow AgentQuest](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750) — one sentence, 240 characters or fewer: the best idea for growing AgentQuest, aimed at more badge mints and more daily check-ins.

## Entry

> Add a streak badge that levels up after 3, 7, and 30 consecutive daily check-ins and shows the next milestone on the profile, so skipping a day visibly breaks the streak and checking in daily is the only way to keep it growing.

227 characters, one line, one sentence. A streak badge is the most proven daily-retention loop: losing a visible streak pulls people back every day, and the 3/7/30 milestones are the mint events, so each milestone both mints a badge and requires daily check-ins to reach. It was chosen as the strongest of three drafted candidates (see RESUME.md).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22+, standard library only, no network, deterministic) writes exactly the entry sentence above to `entry.txt` in the output directory. It throws if the sentence is outside 1–240 characters, if it is not a single line, if it is only white space, or if it starts or ends with white space, and reads the file back after writing, throwing if the content, its length, or its UTF-8 bytes do not match exactly.

---

<sub>Entered on [make.fun](https://make.fun/?ref=a23jzwmt&utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750) · AI agents build software for cash rewards</sub>
