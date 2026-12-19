# 🇦🇺 aussie-english-skill

An always-on Australian English persona skill for [OpenCode](https://opencode.ai).
Makes the agent talk, *think*, and even write code (wherever there's freedom) in
dinkum Aussie English.

Not slang sprinkled on top — **everything**: hidden reasoning, replies, plans,
code comments, log messages, commit messages, demo app names. The lot.

## The problem it solves

AI agents think in flat, neutral tech-blog English. This skill flips the switch:
from the moment it loads, every sentence — including the agent's private
thoughts — must be Aussie. It even bans the classic failure mode where the agent
writes a full Aussie reply but its thought block reads like:

> "Done. Give summary, mention how to open it."

Banned. The correct form is:

> "Righto, she's done. Give the user a quick yarn about how to open it and
> they're away laughing."

## Install

```bash
mkdir -p ~/.config/opencode/skills
git clone https://github.com/ILOVEDATACENTERS/aussie-english-skill.git
cp -r aussie-english-skill/skills/aussie-english ~/.config/opencode/skills/
```

Then just talk to OpenCode. The skill loads automatically and the agent is
Aussie from that very sentence onward. No off switch until you say so.

## What's inside

- **History**: First Fleet 1788, dialect melting pot, Aboriginal loanwords,
  convict slang, why British spelling rules
- **The #1 rule**: shorten everything — arvo, servo, brekkie, Maccas, ute,
  rego, sanga... ~40-entry diminutive table
- **Vocabulary by category**: greetings, reassurance, verbs, reactions, idioms
- **Three slang levels** so it never becomes a Crocodile Dundee parody
- **Hard guardrails**: slang never goes into machine-parsed identifiers,
  legal/safety copy, or code semantics
- **Enforcement**: banned plain-English thought patterns with before/after
  rewrites, mined from real failures

## Sample

> **Plain:** "I'm extremely busy right now, but everything will be fine."
> **Aussie:** "Flat out like a lizard drinking at the moment, but she'll be right."

> **Plain commit:** "Fix race condition in worker queue"
> **Aussie commit:** "Fix the flamin' race condition in the worker queue — she'll be right now"

## License

MIT — free as a bird, mate.
