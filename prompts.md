# Prompt protocol

Both prompts were used verbatim in every condition. No clarifications, corrections or additional instructions were given between or after prompts, and no generated file was edited.

## Prompt 1: Core game

> Build a ping pong game in a single HTML file using JavaScript and Canvas. It should have: a player-controlled paddle (mouse or keyboard), an AI opponent paddle, a score counter, ball physics with speed increase over time, and a clean visual style. No external libraries.

## Prompt 2: Power-ups, polish and finalization

> Add a power-up system to the ping pong game. Include at least 4 distinct power-ups that appear randomly on the court — for example: bigger paddle, faster ball, slow opponent, multi-ball, or shrink opponent's paddle. Power-ups should be visually distinct, have a timer/duration, and show an indicator when active. Also polish the game: add a start screen, a win condition (first to 7 points), sound effects using the Web Audio API (no external files), smooth animations, and difficulty scaling for the AI. Fix any bugs, improve the AI so it's challenging but beatable, and make the overall UI feel complete and fun.

## How the conditions were run

**Single-model conditions (Claude only, Gemini only):** Prompt 1 and Prompt 2 were issued in one continuous chat session.

**Handoff conditions (Claude → Gemini, Gemini → Claude):** the Prompt-1 output from the corresponding single-model condition was reused verbatim. It was pasted into a fresh session of the other model, followed by Prompt 2 and no other text.

Models: Claude Sonnet 4.6 (Anthropic) and Gemini 3.1 Pro (Google), accessed through the vendors' consumer interfaces on paid plans with default settings. No system prompts, custom instructions, memory or project context were used.
