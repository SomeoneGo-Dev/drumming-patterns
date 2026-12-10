# Drumming Patterns

An interactive, browser-based drumming simulator that brings rhythmic patterns to life through synchronized percussion audio, animated drummer movements, and physical limb constraints.

Inspired by the mathematical animation concepts behind Juggling Lab, Drumming Patterns explores the relationship between musical rhythm, human movement, and computer simulation while maintaining its own independent visual identity.

## Launch the Simulator

**[Open Drumming Patterns](https://someonego-dev.github.io/drumming-patterns/)**

No installation, account, or external software required.

## Features

- **65 built-in preset options** — Explore rock, jazz, funk, reggae, Latin rhythms, rudiments, and coordination exercises.
- **Three camera perspectives** — Top-down, audience-facing, and drummer POV.
- **Human and Computer modes** — Explore the difference between modeled human limitations and mathematically possible movements.
- **Interactive pattern editor** — Create and customize rhythms using a color-coded grid.
- **Synchronized percussion audio** — Ten synthesized percussion sounds.
- **Adjustable playback** — Control tempo, playback speed, volume, looping, and individual strike progression.
- **Motion analysis** — Identify unreachable strikes, excessive movement speeds, and physical conflicts.
- **Pattern importing** — Import MIDI, TXT, and JSON files or paste written drum notation directly.
- **AI-assisted pattern creation** — Generate compatible patterns using your preferred AI platform.

## Pattern Editor

Click any square repeatedly to change its strike intensity.

| Color | State | Meaning |
|---|---|---|
| Off-white | Off | No strike |
| Green | Normal | Regular strike |
| Yellow | Accent | Louder strike |
| Orange | Ghost | Quiet strike |
| Red × | Skipped | Strike cannot be performed |

## Human vs. Computer

Both simulation modes enforce two arms, two legs, and fixed limb lengths.

**Human Mode** applies modeled movement-speed and recovery limitations.

**Computer Mode** removes those timing limitations, allowing users to explore extremely fast patterns without introducing additional limbs.

## Create Your Own Patterns

Use the built-in pattern editor or import patterns generated using ChatGPT, Gemini, or another AI platform.

The simulator includes a copyable AI prompt that provides the required notation format. Simply describe the rhythm you want, import the resulting pattern, and press Play.

No AI integration or API key is required.

## Technical Design

Drumming Patterns is built using:

- HTML5
- CSS3
- Vanilla JavaScript
- SVG animation
- Web Audio API
- Local browser storage

The entire simulator operates within a single HTML file. All pattern processing, animation, and audio synthesis occur locally in the browser.

No backend servers or external libraries are required.

## Project Philosophy

Drumming Patterns is a simulator, not a rhythm game. There are no scores, levels, achievements, or competitive objectives.

The purpose is to provide an accessible environment for exploring percussion, rhythmic complexity, coordination, and the relationship between sound and physical movement.

## Current Release

**Version 3.2 — First Public Release**

The simulation uses simplified biomechanics and synthesized percussion rather than a complete anatomical model or recorded acoustic drum samples. Some advanced rudiments and triplet-based patterns are grid-based approximations.

Feedback and bug reports are welcome through the repository's Issues section.

## Creator

Designed and developed by Nicholas Charles Mathews (SomeoneGo-Dev).

[0]
