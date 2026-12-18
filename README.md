# Motion skills for Claude

Four Claude Code skills for building motion graphics and short videos as code.

| Skill | What it does |
|---|---|
| [`motion-graphics`](motion-graphics/) | Short, design-led motion graphics: kinetic type, stat count-ups, charts, logo stings, lower-thirds, maps, animated tweets/headlines, webpage/UI animation. |
| [`motion-design`](motion-design/) | High-end 8–20 s SaaS, app, product and brand animations built as code and rendered to 4K, step by step from brief to sound. |
| [`bang-motion`](bang-motion/) | Cinematic browser motion graphics (promos, openers, kinetic typography, explainers) with HTML, CSS, GSAP and Three.js, rendered to MP4. By Bang Tutorial, MIT licence (see its `LICENSE`). |
| [`motion-doctrine`](motion-doctrine/) | The motion rules for HyperFrames videos: one continuous camera move, the vector law, seams, no idle wobble. |

## Install

Copy any skill folder into `~/.claude/skills/` (or your project's `.claude/skills/`), then restart Claude Code.

```bash
git clone https://github.com/lucentiadigital/motion-skills.git
cp -r motion-skills/motion-graphics ~/.claude/skills/
```

Some skills call for extra tools (HyperFrames, ffmpeg, Node). Each `SKILL.md` lists what it needs.
