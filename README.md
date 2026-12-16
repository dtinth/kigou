# kigou

◆ **Optimize agent responses for easy scanning**

![Before and after](images/before-after.png)

→ Also works for PR descriptions ([dtinth/claw#7](https://github.com/dtinth/claw/pull/7)):

[![Before and after: a PR description](images/before-after-pr.png)](https://github.com/dtinth/claw/pull/7)

## ■ The prompt

> Format your writing for easy scanning. Use kigou (e.g. hishigata, shikaku, yajirushi, komejirushi, marusuuji), jisage and futoji. Don't pack multiple things in one line just to save vertical space.

※ The Japanese words [do most of the work](https://x.com/mattpocockuk/status/2066922013000671731).

## ■ Install

### ① As a Claude Code plugin

```
/plugin marketplace add dtinth/kigou
/plugin install kigou@kigou
```

### ② As a skill file

→ Copy [`skills/kigou/SKILL.md`](skills/kigou/SKILL.md) to `~/.claude/skills/kigou/SKILL.md`

### ③ As a plain prompt

→ Paste the prompt above into your custom instructions or preferences
