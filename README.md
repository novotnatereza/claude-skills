# Claude skills

Skills for [Claude Code](https://claude.com/claude-code).

## podcast-quotes

Picks social-media quotes from an episode of the Czech running podcast **Kecky & Cecky** and cuts them into Instagram Reels in Descript. It covers:

- getting the transcript from Descript
- picking 20 quotes of up to 40 seconds, with plenty of factual, educational ones
- cleaning the text while keeping the guest's spoken Czech
- a review page where the host marks her top picks
- cutting 9:16 reels in Descript in the podcast's visual style: a white title card with a magenta highlight, then Poppins captions

### Install

```sh
git clone https://github.com/novotnatereza/claude-skills.git
cp -r claude-skills/podcast-quotes ~/.claude/skills/
```

Claude Code picks it up the next time it starts. Ask for "quotes for <episode>", or run `/podcast-quotes`.
