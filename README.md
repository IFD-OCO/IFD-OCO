# IFD-OCO

Add-ons and notes for old hardware — tablets, routers and small boards — plus small Windows and AI-agent tools I use every day, published only after they pass on a real device.

## Projects

- **[hdx-comics](https://github.com/IFD-OCO/hdx-comics)** — Fast comic reader for stock Fire OS 4.5.x on the Fire HDX: pages are decoded ahead, so turns take about 0.3 s. Title and author from the book, sorting, reading progress.
- **[fire-hdx-thor-runbook](https://github.com/IFD-OCO/fire-hdx-thor-runbook)** — Checkpoint runbook for the Kindle Fire HDX 7 (thor): unlock, TWRP, LineageOS 14.1 and Mjölnir 1.0 (Android 16) with repartitioning. Written so an AI agent can follow it step by step.
- **[mjolnir-thor-addon](https://github.com/IFD-OCO/mjolnir-thor-addon)** — TWRP add-on for Mjölnir 1.0 (Android 16) on the Kindle Fire HDX 7 (thor): faster boot, CPU tuning and screen-off Wi-Fi reconnection. Install, uninstall and reinstall tested on one device.

### Windows tools

- **[voice-hold](https://github.com/IFD-OCO/voice-hold)** — Hold the right mouse button to dictate in the Claude desktop app; release to send. Uses Claude's own mic button, so no API key or extra speech engine. Built locally from source by the installer.

### AI agent tools

- **[wait-for-human-click](https://github.com/IFD-OCO/wait-for-human-click)** — Your agent needs you to sign in or approve something: it frames the exact button in red in Chrome and wakes up the moment you really click it. Single Node.js file over CDP, no dependencies, never clicks for you.
- **[claude-model-fallback-alert](https://github.com/IFD-OCO/claude-model-fallback-alert)** — Claude Code hook that warns you the moment a session silently falls back to another model — common during bootloader, root and firmware work. `--scan-all` counts the fallbacks you already missed. Python standard library only.

## How I publish

- Every binary release ships SHA-256 checksums, and every tool that installs anything comes with a matching uninstaller.
- Test notes say exactly what was tested, on how many devices, and what was not.
- Third-party binaries are unmodified and come with their source and license.

## Elsewhere

- X: [@IFD_OCO](https://x.com/IFD_OCO) — new releases and test results
- XDA Forums: [IFD-OCO](https://xdaforums.com/m/ifd-oco.13516625/)
