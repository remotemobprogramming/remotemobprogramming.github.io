---
description: >-
  Mob programming never felt right with a coding agent, until the agent became the typist:
  the team talks and points with visual mode, and reviews the result.
author: Simon Harrer
date: 2026-12-11
image:
  path: /images/visual-mode.jpg
  width: 1200
  height: 630
  alt: “Make this bigger.” Visual mode for Claude Code. Talk and point at your screen.
---
## Remote Mob Programming in the Age of Coding Agents

_By [Simon Harrer](https://simonharrer.com), December 2026_

**If you like Remote Mob Programming, you will love [visual-mode.com](https://visual-mode.com).**

I created [mob.sh](https://mob.sh) several years ago to help my team do Remote Mob Programming.
But to be honest, I no longer use the tool.
Pair, mob, or ensemble programming in combination with a coding agent never felt right.
I tried various things, and never found a good working mode.

With [visual mode](https://visual-mode.com) (or just `/visual`), that feeling is back!

<a href="https://visual-mode.com"><img src="images/visual-mode.jpg" alt="“Make this bigger.” Visual mode for Claude Code: talk and point at your screen." width="640" /></a>

### The coding agent is the typist

With visual mode, the coding agent replaces the previously human [typist](typist).
The [rest of the team](restoftheteam) (i.e., everybody but the typist) instructs the typist through visual mode, like we did with a human typist: by talking and pointing at the screen.

_We no longer type. We all are the rest of the team._

### The rest of the team reviews the result

The rest of the team then reviews what the typist has done.
Not the code directly, but the changes in the UI, before/after screenshots, before/after architecture diagrams, etc.

### Why does it work?

- **The agent knows what we mean.**
  The coding agent automatically gets a transcript of what was said, with screenshots of where the mouse cursor clicked.
  So it knows what "make this bigger" means.
- **The agent can take a closer look.**
  If information is missing, the agent can get the full video and analyse it.
- **The agent asks back.**
  If the agent does not know how to solve the issue, it asks back, just as we expect from a [human typist](typist#be-transparent).
  And everyone immediately sees this in the tool as well.
- **The agent hears the whole team.**
  In a call, visual mode also records what the others say, so their words end up in the transcript, too.

### Try it out

Visual mode is free and open source.
It is built for and tested with Claude Code on macOS, and the skill also loads in other coding agents such as Codex, Gemini CLI, or opencode.

Open your coding agent in the project you want to work on, type `/visual`, press _Record_, talk and point, and press _Implement_.

Feel free to try it out at [visual-mode.com](https://visual-mode.com), and give [feedback](https://github.com/simonharrer/visual-mode/issues)!

Thanks to Michael Kutz for triggering this framing!

## Just Sharing
I'm [just sharing what works for me](https://justsharing.dev/).
It might help you as well.
