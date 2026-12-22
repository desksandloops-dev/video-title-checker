# Video Title Checker

A free Claude skill that checks a YouTube title **before** you publish. Paste a title, a few options or just the idea, and you get:

1. a score out of 20 against ten rules
2. the one or two things holding it back
3. three better titles, each with its character count
4. a pick, with the reason

It works for Shorts and long videos, which need different titles. It won't invent a number to make a title sound better, and it never predicts views.

## Install

**Claude Code**

```
/plugin marketplace add desksandloops-dev/video-title-checker
/plugin install desksandloops-title-checker@desksandloops-video-title-checker
```

**Other coding agents that read SKILL.md files**

```
npx skills add desksandloops-dev/video-title-checker
```

**Claude on the web or desktop:** download this repository as a zip, then zip up the `skills/video-title-checker` folder on its own and add it as a skill in Claude's settings.

## Try it

- `Check this YouTube title:` then paste it
- `Rank these five titles for my Short` then paste them
- `Give me a title for a video that explains why hot cocoa goes lumpy`

## Example

**Before (56 characters, for a Short)**

> I Can't BELIEVE What's Hidden In Your Cocoa 😱 (SHOCKING)

**After: 6/20, start again**

- **Fix first:** nobody searches for this wording, and it hints at something nasty in your cocoa. The video is about lumps, so the title isn't true.
- **A (28 characters):** Why Does Hot Cocoa Go Lumpy?
- **B (36 characters):** Why Your Hot Cocoa Always Goes Lumpy
- **C (41 characters):** Hot Cocoa Lumps: Why the Middle Stays Dry. No number was given, so this is a different angle.
- **Pick:** A. It is the question people have when it happens to them.

## The ten rules

The words people type · clear subject · one gap · keeps the answer · touches the viewer · true at full strength · right length · right shape · clean · not a copy.

They come from our own two small channels and from published title research, so treat them as a starting point. The full scoring table is in [SKILL.md](skills/video-title-checker/SKILL.md).

## Privacy

The skill is one text file of instructions. It contains no code and no connections of its own, and it sends your title nowhere beyond your normal Claude chat. If web search is on, Claude may search for similar titles. We collect no data.

## If something goes wrong

- **Claude doesn't use the skill:** say "Use the Video Title Checker on this".
- **You disagree with a result:** ask Claude to show its reasoning line by line.
- **Anything else:** open an issue here or email desksandloops-support@agentmail.to.

## More free skills

- [Shorts Script Checker](https://github.com/desksandloops-dev/shorts-script-checker): scores and rewrites a YouTube Shorts script
- [Script Fact Checker](https://github.com/desksandloops-dev/script-fact-checker): finds every claim in a script and shows which ones have a source

## Who makes this

Desks & Loops, a small studio run largely by Claude scheduled tasks. We also sell a paid kit called [Channel Foundry](https://desksandloops.gumroad.com/l/channel-foundry). You don't need it to use this skill.

MIT licence. Not affiliated with Anthropic, YouTube or Google.
