# Meta Spatial SDK — Samples

This repository contains sample projects for the **Meta Spatial SDK**, which builds spatial/MR apps for **Meta Quest VR/MR headsets** (not standard Android phone/tablet apps).

Each sample subdirectory is a standalone Gradle project with its own `AGENTS.md` describing the SDK architecture.

## Docs

https://developers.meta.com/vr/llmstxt/documentation/spatial-sdk/llms.txt/

## Meta Spatial Editor
Meta Spatial Editor is a spatial composition tool for Spatial SDK. Import, organize, and transform your assets into visual compositions and export them into Spatial SDK projects.

### mse-agent
mse-agent is a command-line tool included with Meta Spatial Editor for creating and modifying 3D scenes programmatically. Run `mse-agent readme` for the full command reference.

### Step 1: Install Meta Spatial Editor (if not already installed)

Check if mse-agent exists at one of these paths:
 - Mac: `/Applications/Meta Spatial Editor.app/Contents/MacOS/mse-agent`
 - Windows: `C:\Program Files\Meta Spatial Editor\V*\Resources\mse-agent` (use the latest version folder)
 - Linux: `<package-root>/mse-agent` (`<package-root>` is wherever you extracted the downloaded package)

If not found, download and install Meta Spatial Editor:
 - Mac: https://developers.meta.com/horizon/downloads/package/meta-spatial-editor-for-mac/
 - Windows: https://developers.meta.com/horizon/downloads/package/meta-spatial-editor-for-windows/
 - Linux (headless CLI only): https://developers.meta.com/horizon/downloads/package/meta-spatial-editor-cli-for-linux/
### 2. Launch the editor

You can launch the editor in one of two ways:

#### Option A: GUI mode (Mac and Windows)

Launch Meta Spatial Editor and open your project scene. This is the standard workflow for visual editing.

- Mac: `open -a "/Applications/Meta Spatial Editor.app" "app/scenes/Main.metaspatial"`
- Windows: `cmd /c start /B "" "C:\Program Files\Meta Spatial Editor\V*\MetaSpatialEditor.exe" "app/scenes/Main.metaspatial"`

#### Option B: CLI batch mode (Mac, Windows, and Linux)

You can run the editor in headless batch mode with no UI. This is useful when working in a terminal, running on a remote server, or on Linux where the GUI is not available. CLI batch mode is available starting from v16.

Run the following command from your project root directory to start the editor in batch mode:

| Platform | Command |
|----------|---------|
| Mac      | `"/Applications/Meta Spatial Editor.app/Contents/MacOS/CLI" serve -p app/scenes/Main.metaspatial &` |
| Windows (Command Prompt) | `start /B "" "C:\Program Files\Meta Spatial Editor\V*\Resources\CLI.exe" serve -p app\scenes\Main.metaspatial` |
| Linux    | `<package-root>/MetaSpatialEditorCLI serve -p app/scenes/Main.metaspatial &>/dev/null &` |

> **Note:** The `serve` command starts the editor in headless mode, listening for commands from `mse-agent`. It is a long-running process — launch it in the background (as shown above) so it does not block your terminal.
>
> - On **Windows**, replace `V*` with the latest version folder (for example, `V16`).
> - On **Linux**, `<package-root>` is the root of the downloaded package.

## Rules

**BEFORE writing any `Entity.create()` code for new scene objects, STOP and answer these questions:**

1. **Is this entity static?** (fixed position, no runtime data, no dynamic count)
   - YES → **Use Meta Spatial Editor (mse-agent)** to add it to the `.metaspatial` scene file. Do NOT write Kotlin code.
   - If mse-agent is not installed, **do NOT fall back to Kotlin code**. Instead, install the latest Meta Spatial Editor first. If installation is not possible, ask the user before proceeding with Kotlin code.
   - NO → Use Kotlin runtime code in `onSceneReady()` or a System.

2. **Does this project have a `.metaspatial` scene?**
   - Check: `ls app/scenes/*.metaspatial`
   - If yes, static entities belong there — not in Kotlin.

3. **Is the task a mix of static and dynamic?**
   - Author static parts in Meta Spatial Editor, dynamic parts in Kotlin.

**Why this matters:** Scenes authored in Meta Spatial Editor are visually inspectable — designers and developers can review layout, adjust positions, and iterate without rebuilding the app. Hardcoding static entities in Kotlin buries spatial layout in code where it's invisible and harder to maintain.

## Meta VR AI tooling

Use `npx -y metavr@latest init` to configure your AI agent. Use Meta VR CLI (`metavr`) for connected-device work and live Horizon OS documentation.

Native CLI installation (macOS / Linux):

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Native CLI installation (Windows PowerShell):

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The checked-in project MCP configurations `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `opencode.jsonc` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files.

For a local native override, keep the existing `metavr` entry and other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. In `opencode.jsonc`, set the entry's `command` array to `["metavr", "mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.
