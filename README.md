<a name="xbox-remote-control"></a>![Xbox Remote Control — A laptop and game controller share a red signal above the desk.](assets/skill-cover.png)

**Xbox Remote Control lets a coding agent navigate console settings through Xbox Remote Play in your browser.**

[Requirements](#requirements) · [Install](#install) · [Scope and limits](#scope-and-limits)

<details>
<summary><strong>Try a settings check</strong></summary>

Show me where to find the controller vibration setting. Read the current value from the screen and stop there. Leave every setting unchanged.

</details>

Remote Play streams the console screen into a browser tab. The skill sends one virtual gamepad input at a time, checks the screen and hands control back to you.

**Menus and settings only.** No competitive play, purchases, uninstalls or account changes.

## What is in here

| Path | Purpose |
|---|---|
| `xbox-remote-control/SKILL.md` | The procedure: connect, take control, find settings, change, verify, hand back |
| `xbox-remote-control/scripts/vpad.js` | Virtual gamepad helper run inside the Remote Play page (`window.xb`) |
| `xbox-remote-control/references/any-game.md` | How to find and map settings in a game with no notes yet |
| `xbox-remote-control/references/games/` | One menu map per game already worked through |

## Requirements

- An Xbox with remote features enabled and Power mode set to Sleep.
- A Chromium-based browser tool the agent can drive: run page scripts, click, and take screenshots.
- The console owner signed in at xbox.com in that browser. The agent never handles the password.

## Install

Copy the `xbox-remote-control` folder into the skills directory your agent reads, for example:

```bash
cp -R xbox-remote-control ~/.claude/skills/
```

## Scope and limits

- Menus and settings only. No input during online or competitive play.
- No purchases, uninstalls, account or security changes.
- Every change is recorded before and after, and re-read after saving.

## Tested status

Run end to end on an Xbox Series console with Call of Duty: Warzone (November 2026). Other games use the same input path; their menus are discovered on first use with `references/any-game.md` and recorded under `references/games/`.
