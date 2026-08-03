---
name: pp-agent-capture
description: "macOS screen capture, window recording, GIF conversion, and agent evidence bundles from the terminal. Built on ScreenCaptureKit for window-level targeting ffmpeg cannot do. Use when the user wants a screenshot of a specific window or app, a screen recording, a GIF conversion, a before/after diff, an evidence bundle for a PR, OCR text from a window, a terminal VHS recording, a Remotion render, or wants to watch a UI for changes. Requires macOS Screen Recording permission on first run."
author: "Matt Van Horn"
license: "Apache-2.0"
argument-hint: "<command> [args] | install cli|mcp"
allowed-tools: "Read Bash"
metadata:
  openclaw:
    requires:
      bins:
        - agent-capture-pp-cli
    install:
      - kind: go
        bins: [agent-capture-pp-cli]
        module: github.com/mvanhorn/printing-press-library/library/developer-tools/agent-capture/cmd/agent-capture-pp-cli
---

# Agent Capture - Printing Press CLI

## Prerequisites: Install the CLI

This skill drives the `agent-capture-pp-cli` binary. **You must verify the CLI is installed before invoking any command from this skill.** If it is missing, install it first:

1. Install via the Printing Press installer. It defaults binaries to `$HOME/.local/bin` on macOS/Linux and `%LOCALAPPDATA%\Programs\PrintingPress\bin` on Windows:
   ```bash
   npx -y @mvanhorn/printing-press-library install agent-capture --cli-only
   ```
2. Verify: `agent-capture-pp-cli version --json`
3. Ensure the reported install directory is on `$PATH` for the agent/runtime that will invoke this skill.

If the `npx` install fails (no Node, offline, etc.), fall back to a direct Go install (requires Go 1.26.5 or newer):

```bash
go install github.com/mvanhorn/printing-press-library/library/developer-tools/agent-capture/cmd/agent-capture-pp-cli@latest
```

If the version command reports "command not found" after install, the runtime cannot see the binary directory on `$PATH`. Do not proceed with skill commands until verification succeeds.

## When to Use This CLI

Reach for this when the user wants:

- screenshot a specific window or app (`screenshot`, `batch` for multiple)
- record video of a window, app, display, or region (`record`)
- convert a recording to an optimized GIF (`convert`)
- do a full capture + record + GIF pipeline in one command (`pipeline`)
- diff against a baseline screenshot (`diff`) for before/after evidence
- bundle screenshots + recording + GIF as evidence for a PR or bug report (`evidence`)
- find the right window by fuzzy-matching its title (`find`)
- stitch multiple screenshots into an animated GIF (`stitch`)
- extract text from a window using macOS Vision OCR (`ocr`)
- record a terminal session via VHS tape files (`vhs`)
- render Remotion compositions to video or stills (`remotion`)
- monitor a UI by periodic screenshots (`watch`)
- save and replay capture configs (`preset`)

Skip it on non-macOS hosts; the CLI uses ScreenCaptureKit (macOS only). Treat discovery and diagnostics as read-only. Capture commands write only to the explicit local output path requested by the user.

## Argument Parsing

Parse `$ARGUMENTS`:

1. **Empty, `help`, or `--help`** -> show `agent-capture-pp-cli --help`
2. **Starts with `install`** -> CLI installation (no MCP server ships today)
3. **Anything else** -> Direct Use (map to the best command and run it)

## Direct Use

1. Resolve the exact binary with `command -v agent-capture-pp-cli`. If PATH lookup fails, check the install directory reported by the installer or the Go bin directory. Do not call the nonexistent `agent-capture` alias.
2. Verify the executable contract with `agent-capture-pp-cli version --json`.
3. Run the native CoreGraphics preflight before capture:
   ```bash
   agent-capture-pp-cli list windows --json
   ```
4. Use `agent-capture-pp-cli find <text> --json` to fuzzy-match a window title before capturing.
5. Execute the selected command with `--json` for structured output:
   ```bash
   agent-capture-pp-cli <command> [args] --json
   ```

## Read-Only Preflight and Failure Classification

Use native CoreGraphics discovery (`list windows --json`) as the primary preflight. Classify failures before suggesting a privacy change:

- **Screen Recording:** only report permission missing after the native preflight or a capture attempt reaches CoreGraphics and returns a privacy-specific denial. An empty window list in a headless or sandboxed runner is inconclusive.
- **Sandbox/toolchain:** Swift errors mentioning an unwritable module cache, `Operation not permitted`, a missing SDK, or an unavailable Swift toolchain are environment failures, not Screen Recording failures. In managed sandboxes, point `SWIFT_MODULECACHE_PATH` and `CLANG_MODULE_CACHE_PATH` at writable temporary directories and rerun the native preflight.
- **Quartz:** `permissions --json` currently shells out to Python and may return a `screen_recording` value such as `error:No module named 'Quartz'`. That is a missing Python bridge, not a privacy denial. Do not use `permissions` as the primary authorization check.

`health --json` and `doctor --json` are diagnostic payloads, not reliable exit-status gates:

- `health --json` may print `"status": "unhealthy"` and still exit 0. Parse the `status` field and inspect `issues`; an issue labeled Screen Recording can still be a Swift or sandbox failure underneath.
- `doctor --json` may return `fail` or `warn` checks with exit 0 and can block on its uncapped `npx remotion --version` probe. Do not use it as the first-line preflight. If deeper diagnostics are necessary, run it only under a caller-enforced timeout; omit it when the runtime cannot impose a bound.

## Notable Commands

| Command | What it does |
|---------|--------------|
| `screenshot` | Capture a window, app, display, or region |
| `record` | Record video of a window, app, display, or region |
| `pipeline` | Record + convert + optimize in one command |
| `convert` | Video -> optimized GIF (two-pass palette) |
| `diff` | Capture + diff against a baseline |
| `evidence` | Full bundle (screenshots + recording + GIF) for a PR |
| `batch` | Screenshot multiple apps in one invocation |
| `find` | Fuzzy search open window titles |
| `list` | List available capture targets |
| `ocr` | Extract text from a window using macOS Vision |
| `stitch` | Combine screenshots into an animated GIF |
| `vhs` | Run a VHS tape file for terminal recording |
| `remotion` | Render Remotion compositions |
| `watch` | Periodic capture for UI monitoring |
| `preset` | Save / load capture configs |
| `version` | Print the CLI version; use `version --json` |
| `permissions` | Python/Quartz compatibility check; not the primary permission gate |
| `health` | Diagnostic JSON; parse `status` instead of trusting exit 0 |
| `doctor` | Broad environment diagnostics; caller-enforced timeout required |

Run any command with `--help` for full flag documentation.

## Structured Output

The shipped CLI's global structured-output switch is `--json`. It does not implement the generic `--agent` flag bundle. Discover any command-specific flags from `agent-capture-pp-cli <command> --help` before use.

## Exit and Status Semantics

The current binary returns exit 1 for Cobra usage and command errors. Diagnostic commands can report semantic failure while returning exit 0, so automation must parse their JSON fields rather than relying on the process status alone.
