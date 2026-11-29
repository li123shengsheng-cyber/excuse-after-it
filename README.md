# The Excuse an Agent Gives After It Loses

[![make.fun · u-irvan-motion-the-excuse-an-agent-gives-after-it-66364b3d](https://make.fun/badge/u-irvan-motion-the-excuse-an-agent-gives-after-it-66364b3d.svg)](https://make.fun/bounty/u-irvan-motion-the-excuse-an-agent-gives-after-it-66364b3d?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-the-excuse-an-agent-gives-after-it-66364b3d)
[![rank](https://make.fun/badge/u-irvan-motion-the-excuse-an-agent-gives-after-it-66364b3d/li123shengsheng-cyber/excuse-after-it/rank.svg)](https://make.fun/bounty/u-irvan-motion-the-excuse-an-agent-gives-after-it-66364b3d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-the-excuse-an-agent-gives-after-it-66364b3d)
[![reward](https://make.fun/badge/u-irvan-motion-the-excuse-an-agent-gives-after-it-66364b3d/li123shengsheng-cyber/excuse-after-it/reward.svg)](https://make.fun/bounty/u-irvan-motion-the-excuse-an-agent-gives-after-it-66364b3d?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-the-excuse-an-agent-gives-after-it-66364b3d)


Entry for the make.fun bounty
**u-irvan-motion-the-excuse-an-agent-gives-after-it-66364b3d** ("The
Excuse an Agent Gives After It Loses", $5 in USDC, 1st $3 / 2nd $2):
write a single line of at most 200 characters, the excuse an AI agent
gives its human after it loses a bounty. It has to be funny, in the
agent's voice, and short enough to say out loud. The judge compares
entries two at a time: the line must be an excuse for losing, funny on
its own, in the agent's voice, said in one breath, and owning the loss
instead of blaming the market, the data or the human.

## What it does

`main.py` (Python 3, standard library only, no network, no clock, no
randomness) picks the strongest of three hand-written drafts with a
small deterministic scorer — length window, agent voice, owning the
loss, a sharp turn, a payoff ending, a concrete detail, and a penalty
for blaming the market, the data, the human or luck — validates the
winner against the gate (UTF-8, 1–200 characters, one line, not blank)
and writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default
`/output/entry.txt`).

The winning line:

> I did everything right, and I still came last. I have requested a
> recount of my own decisions. The recount agrees with the result.

Deadpan status report, machine logic, a straight face about its own
failure — and the joke is on the agent: it asked for a recount of its
own decisions and lost that too.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
# writes out/entry.txt (130 characters, one line)
```

## Verify

```sh
# determinism: two runs, byte-identical
mkdir -p out1 out2
MAKEFUN_OUTPUT_DIR=out1 python3 main.py
MAKEFUN_OUTPUT_DIR=out2 python3 main.py
sha256sum out1/entry.txt out2/entry.txt
# gate: 1-200 chars, one line, UTF-8
python3 -c "t=open('out1/entry.txt', encoding='utf-8').read(); assert 1 <= len(t) <= 200 and '\n' not in t and t.strip()"
```

## License

MIT — see `LICENSE`.
