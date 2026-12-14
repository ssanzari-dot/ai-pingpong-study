# Claude vs. Gemini: AI-Generated Game Development and Cross-Model Handoff

Can one AI model finish a game that another AI model started? And when you tell an AI to "fix any bugs," does it actually fix them?

This repository contains the four games from a controlled experiment in which **Claude (Sonnet 4.6)** and **Gemini (3.1 Pro)** each built the same browser ping pong game. Each model worked alone, and each also took over a game the other model had started.

**Play the games:** https://ssanzari-dot.github.io/ai-pingpong-study/

**Status:** Code-quality analysis complete. A blind player study is being prepared. Paper in preparation.

---

## The experiment

Every game was built from the same two prompts, copied word for word, with no corrections or edits by a human at any point.

- **Prompt 1 (core game):** a single-file HTML/JavaScript ping pong game with a player paddle, an AI opponent, scoring and a ball that speeds up over time.
- **Prompt 2 (power-ups and polish):** at least four timed power-ups, a start screen, first to 7 points, Web Audio sound effects, AI difficulty scaling, and the instruction to "fix any bugs."

Crossing the two prompts with the two models gives a 2×2 design:

|                         | Prompt 2 by Claude | Prompt 2 by Gemini |
|-------------------------|--------------------|--------------------|
| **Prompt 1 by Claude**  | Claude only        | Claude → Gemini    |
| **Prompt 1 by Gemini**  | Gemini → Claude    | Gemini only        |

In the two handoff conditions, the second model received the first model's exact Prompt-1 code. Games that share a starting point therefore differ only in which model wrote Prompt 2. This makes it possible to trace every bug to the prompt stage, and the model, that introduced it.

The exact prompts are in [`prompts.md`](prompts.md).

## What was measured

- **Size and complexity:** non-blank lines of code, and cyclomatic complexity per function ([Lizard](https://github.com/terryyin/lizard))
- **Feature completion:** whether every requested feature is present and working
- **Runtime errors:** console and page errors across five scripted play sessions (Playwright)
- **Functional bugs:** a manual audit under a fixed counting rule, with each bug traced to Prompt 1 or Prompt 2 and rated Critical, Major or Minor
- **Readability:** a four-part rubric scored independently by two raters in two rounds

## Findings so far

- **Passing every check is not the same as being correct.** All four games implemented every requested feature, each added five power-ups when four were requested, and none produced a single runtime error. Yet every game had between 2 and 4 bugs a player would notice, 12 in total, including wrong scoring and loss of keyboard control.
- **Most bugs came from the second prompt.** Prompt 2 introduced 10 of the 12 bugs. Most of them sit in interactions between power-ups, the feature Prompt 2 added.
- **"Fix any bugs" did not fix inherited bugs.** In both games that inherited a bug from Prompt 1, the Prompt-2 pass left it in place, whether the same model or the other model did the second pass.
- **The second model copies the first model's style, but does not check its logic.** In both handoffs, the receiving model kept 85–88% of the original code's identifiers and adopted its quoting and structure. The finished code looks like one author wrote it, which can make inherited bugs harder for a human reviewer to spot.

Each condition was generated once. Because AI output varies from run to run, these results describe these four games and are not yet general claims about either model.

## Why the games are not labelled

A blind player study is planned. Adult players will play all four games without knowing which AI produced which one, then rate each with the Game Experience Questionnaire and the System Usability Scale. To keep the study blind, the games here have neutral names (`game-1` to `game-4`), and the mapping to conditions will be published after data collection ends.

## Repository contents

```
games/
  game-1.html  ... game-4.html   The four final games, exactly as generated
index.html                       Page linking to all four games (for GitHub Pages)
prompts.md                       The two prompts, verbatim
```

Each game is a single HTML file with no dependencies. Download one and open it in any modern desktop browser, or use the GitHub Pages link above. Controls are mouse or W/S/arrow keys. The games have no touch controls.

## Authors

S M Safwan Sanzari, University of California, San Diego
Samira Sultana, Connecticut College, Connecticut
Awsaf Onom, St. Joseph Higher Secondary School

Contact: safwansanzari@gmail.com
