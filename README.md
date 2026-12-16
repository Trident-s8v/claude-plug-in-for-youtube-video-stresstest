# ELI10 Tech Channel

A local-first, Git-tracked workflow for producing and stress-testing 10–20 minute animated
"Explain Like I'm 10" videos about tech and software, using Claude Code subagents as an adversarial review panel.

> ELI10 is a *teaching style*, not a kids' channel. Videos are positioned as **Not Made for Kids** (general audience).

## What this repo does
1. Holds your scripts, prompts, agent configs and review reports (all tracked in Git).
2. Inspects rendered videos: frames every 5s, contact sheets, transcript, dead-air detection.
3. Runs `/stress-test` to have four specialist reviewers attack a script or render before you upload.

## Layout
| Path | Purpose |
|---|---|
| `CLAUDE.md` | Channel rules Claude Code follows (format, pacing, monetization safety) |
| `scripts/` | One script per video, `YYYY-MM-DD-topic-slug.md`, with `[VISUAL: ...]` beats and durations |
| `assets/` | Art, fonts, SFX lists, `LICENSES.md` (large media is gitignored) |
| `renders/` | Rendered `.mp4` files (gitignored) |
| `reviews/` | Saved stress-test reports (tracked) |
| `tools/inspect_video.py` | Frame, contact-sheet, transcript and dead-air extractor |
| `.claude/agents/` | The four reviewers |
| `.claude/commands/stress-test.md` | The `/stress-test` orchestrator |

## Setup (Windows)
1. Install Python 3.10+ (tick "Add to PATH") and Git.
2. Install ffmpeg: `winget install Gyan.FFmpeg`, then reopen your terminal.
3. Create the environment:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
4. Optional, for real transcripts: `pip install faster-whisper`
5. Verify: `python tools/inspect_video.py --check`
6. Install Claude Code and run `claude` from this folder.

macOS/Linux: same steps, with `source .venv/bin/activate` and your package manager for ffmpeg.

## Usage
Inside Claude Code, from the repo root:
```
/stress-test scripts/2026-12-20-how-wifi-works.md
/stress-test renders/how-wifi-works.mp4
```
For an `.mp4`, the tool runs first and the results land in `temp_frames/<name>/`:
`frame_00m05s.jpg ...`, `contact_sheet_01.jpg ...`, `transcript.md`, `report.md`.

The consolidated report is saved to `reviews/<name>-stress-test-<date>.md` with a verdict:
**SHIP / REVISE / REWRITE / BLOCKED**.

## The review panel
| Agent | Persona | Checks |
|---|---|---|
| `eli10-clarity-auditor` | The Impatient 10-Year-Old | Unexplained jargon, abstract sentences, missing analogies, 15s+ textbook stretches |
| `retention-pacing-editor` | The Ruthless Retention Editor | First-30s hook, static visuals over 6s, dead air, slow transitions |
| `youtube-policy-guard` | The Monetization & Policy Guard | Repetitive/inauthentic content, templated phrasing, synthetic-content disclosure, audience setting, copyright |
| `ctr-packaging-strategist` | The Thumbnail & CTR Strategist | Search intent, 5 title alternatives, 3 thumbnail concepts (3 words max each) |

## Recommended workflow
1. Write the script. 2. `/stress-test` it and fix BLOCKER and MAJOR items. 3. Render.
4. `/stress-test` the render. 5. Commit scripts and reviews. 6. Upload only on SHIP, after re-checking live YouTube policy pages.

## Limitations (read these)
- The agents' scores are heuristics from a language model, not audience data. Real retention graphs beat any rubric.
- The policy guard works from general knowledge of YouTube rules, which change. Always re-verify disclosure and monetization wording on YouTube Help before upload.
- Contact sheets sample every 5s, so a 3-second static shot can slip through. Lower it with `--interval 3`.
- Without whisper installed, you get silence detection only, no transcript.
- Never commit media or secrets. `.gitignore` covers common media types and `.env`.

## Commit conventions
Track: `scripts/`, `reviews/`, `.claude/`, `tools/`, `CLAUDE.md`, `README.md`. Don't track: renders, audio, `temp_frames/`.
