# Coding agents and MCP servers for building 3D Godot games

Research date: 2026-12-19. GitHub star counts and last-push dates come from `gh search repos` run on 2026-12-19. Only GitHub pages could be fetched in full. news.ycombinator.com, dev.to, ziva.sh, agentkitdrawer.com and openredsoftware.com were blocked by the session network, so claims from those sites rest on search-engine summaries and are marked "(snippet only)". Many non-GitHub sources are vendor blogs that sell a Godot AI product; they are flagged as such.

## Which Godot MCP servers / agent integrations exist, what do they do, how popular are they, and which Godot versions do they target?

### Takeaway
The field is crowded and fragmented: dozens of Godot MCP servers, with no official one. There are two main designs. (1) CLI or headless servers launch Godot as a subprocess; the original is Coding-Solo/godot-mcp, the most-starred at about 7.2k but largely unchanged since April 2026. (2) Editor-plugin bridges control a live editor over WebSocket, run the game, inject input and take screenshots; examples are hi-godot/godot-ai (about 4.2k), godot-mcp-pro, GDAI MCP and satelliteoflove. Nearly all target Godot 4.x, many 4.4+ or 4.5+, and the newest require 4.7. Skill packs and "agent harness" repos (Godogen at about 7.8k) are a second, separate category.

### Cited Findings
**Popularity snapshot (stars, created → last push, as of 2026-12-19)** — [GitHub search via gh CLI](https://github.com/search?q=godot+mcp&type=repositories&s=stars)
- htdt/godogen: 7,751 stars (2026-02 → 2026-11). Claude Code/Codex/Antigravity skills, not an MCP server.
- Coding-Solo/godot-mcp: 7,156 stars, last push 2026-04-16.
- hi-godot/godot-ai: 4,196 stars (created 2026-04-12, pushed 2026-12-18).
- yurineko73/Godot-MCP-Native: 899 (a Chinese-language project; the MCP server is written in Godot's native HTTP with no dependencies).
- youichi-uda/godot-mcp-pro: 657 (created 2026-02, active 2026-12-18).
- ee0pdt/Godot-MCP: 625, last push 2025-03-19, so effectively stale.
- DaxianLee/godot-mcp: 568. tugcantopaloglu/godot-mcp: 566. tomyud1/godot-mcp: 461. IvanMurzak/Godot-MCP: 450 (C#, cloud link to ai-game.dev). satelliteoflove/godot-mcp: 204. NPGameDev/godot-mcp-toolkit: 179. Erodenn/godot-mcp-runtime: 118. wgt19861219/godot-mcp-enhanced: 108. 3ddelano/gdai-mcp-plugin-godot: 104 (the repo is a distribution page; the product is sold at gdaimcp.com). bradypp/godot-mcp: 89 (stale since 2025-05). Nihilantropy/godot-mcp-docs (a docs-only MCP): 75.
- In-editor chat assistants that are not MCP-first: FlamxGames/godot-ai-assistant-hub, 325 (since 2024-10); fennaraOfficial/fennara-godot-ai, 330. Skill repos: alexmeckes/godot-claude-skills, 77; Randroids-Dojo/Godot-Claude-Skills, 49.

**Coding-Solo/godot-mcp (CLI/headless style)** — [README](https://github.com/Coding-Solo/godot-mcp)
- 14 tools: `launch_editor`, `run_project`, `get_debug_output`, `stop_project`, `get_godot_version`, `list_projects`, `get_project_info`, `create_scene`, `add_node`, `load_sprite`, `export_mesh_library`, `save_scene`, `get_uid`, `update_project_uids`.
- Simple operations call the Godot CLI. Complex ones (creating scenes, adding nodes) run a bundled `godot_operations.gd` that takes JSON parameters. UID tools need Godot 4.4+. The README mentions no screenshots.
- Install: `claude mcp add godot -- npx @coding-solo/godot-mcp`. There is also Cursor and Cline config; `GODOT_PATH` is optional.

**hi-godot/godot-ai (editor bridge)** — [README](https://github.com/hi-godot/godot-ai)
- Architecture: MCP client → `godot-ai attach` (stdio) → Python server (HTTP on 8642) → Godot editor plugin (WebSocket on 9500, local connections only). Several editors can share one server.
- It builds scenes (the example adds a Camera3D), reads the scene tree, checks GDScript syntax, reloads and attaches scripts, writes and patches `.cs` files, and runs the scene test suite. C# builds have to be run separately to see compiler errors.
- New installs need Godot 4.7+. It is installed from the Godot Asset Store. MIT license. Telemetry is on by default and can be disabled.
- Security warning: connected clients "can run project code in the editor with your user account's permissions."

**youichi-uda/godot-mcp-pro (freemium)** — [README](https://github.com/youichi-uda/godot-mcp-pro)
- Free edition has 63 tools: project, scenes, nodes, scripts (including a C# build tool and a class reference), resources, 2D/3D/UI/animation (including 3D materials and collision shapes), the running game (live scene tree, run game scripts), input simulation (keys, mouse, action sequences), and editor and game screenshots.
- The paid version is $15 one-time with about 207 tools. It adds bug replay, test scenarios, screenshot comparison, GUT suites, multi-frame watching, broken-reference repair, and AI-set checkpoints that the AI can revert to. The README reports more than 3,700 purchases on itch.io.
- Godot 4.4+; tested on 4.4.1, 4.5.1, 4.6.2, 4.7.2 (.NET) and 4.8. The plugin is MIT and the server is PolyForm Shield.
- Supported clients: Claude Code, Codex, Claude Desktop, Cursor, VS Code, Antigravity, Gemini CLI, Windsurf, Junie, OpenCode and Cline.
- The same author publishes godot-qa, a headless CI playtest runner with input replay and screenshot diff, and pop-survivors-plus, "a survivors-like... written entirely by an AI (Claude Code + Godot MCP Pro)". — [GitHub search](https://github.com/youichi-uda?tab=repositories)

**GDAI MCP (3ddelano)** — [README](https://github.com/3ddelano/gdai-mcp-plugin-godot)
- Creates scenes, nodes, resources and scripts. Reads and sets node properties. Reads debugger output, logs and script errors (`get_open_script_errors`). Searches `res://`. Can now take editor and running-game screenshots.
- Godot 4.1+. Clients: Cursor, Claude Desktop, Windsurf, and VS Code (Copilot, Cline, Roo). Proprietary ("All rights reserved"); the README advises not committing the plugin to a public repo.

**satelliteoflove/godot-mcp (strongest 3D/runtime focus found)** — [README](https://github.com/satelliteoflove/godot-mcp)
- 21 tools with 86 actions.
- `godot_scene3d` returns "engine-computed 3D transforms, bounding boxes, and visibility for spatial reasoning".
- `godot_editor_read` takes game screenshots and reads the error log.
- `godot_input` injects actions, joypad input, keys, mouse-look and text.
- `godot_game_time` freezes the clock and steps it by fixed slices or until a condition holds, for deterministic playtests. `godot_runtime_state` returns live state as JSON, and `godot_exec` runs GDScript inside the game.
- `godot_docs` fetches docs matched to the editor's version. There are also GridMap tools and mesh validation.
- Godot 4.5+ (it needs the Logger class), Node 20+. The editor addon reaches the running game through Godot's debugger protocol.

**Other notable servers**
- tugcantopaloglu/godot-mcp: "162 tools... GDScript and C#/.NET. Tested with Godot 4.7." — [GitHub](https://github.com/tugcantopaloglu/godot-mcp)
- Fulviuus/godot-mcp: project inspection, scene and script parsing, headless exports, live game control (eval, scene tree, hot reload, screenshots) and API docs. It vendors the tugcantopaloglu tool suite. — [GitHub](https://github.com/Fulviuus/godot-mcp)
- wgt19861219/godot-mcp-enhanced: "Godot 4.5-4.7: 33 tools / 199 actions, 3-layer architecture (headless + editor + game bridge)... recording & frame-verify, cross-version CI". — [GitHub](https://github.com/wgt19861219/godot-mcp-enhanced)
- beckettlab/beckett-godot-mcp: runs inside the editor with no sidecar process and no Node.js. Supports GDScript and C#, validates before writing, Godot 4.2+. — [GitHub](https://github.com/beckettlab/beckett-godot-mcp)
- regiellis/godot-mcp-go: a CLI-first design where "MCP is an optional interface". — [GitHub](https://github.com/regiellis/godot-mcp-go)
- mkdevkit/godot-mcp (Node + WebSocket plugin, 4.4+), slangwald/godot-mcp (Python, 4.6), NPGameDev (4.2+, 150+ operations, GDScript extension API). — [mkdevkit](https://github.com/mkdevkit/godot-mcp), [slangwald](https://github.com/slangwald/godot-mcp), [NPGameDev](https://github.com/NPGameDev/godot-mcp-server)
- A third-party Godot MCP server listed 3D tools `add_mesh_instance, setup_camera_3d, setup_lighting, setup_environment, add_gridmap, set_material_3d` (snippet only). — [better-design.com roundup](https://better-design.com/blog/godot-mcp); [DeepWiki on godot-mcp-pro scene workflows](https://deepwiki.com/youichi-uda/godot-mcp-pro/6.1-scene-building-workflows)
- There is a Godot DAP (debug adapter protocol) MCP project, transitionmatrix/godot-dap-mcp-server. — [GitHub](https://github.com/transitionmatrix/godot-dap-mcp-server)

### Inferences
- Popularity is shifting from the headless "launch and read logs" pattern (Coding-Solo, ee0pdt, stale since 2025) to editor-plugin bridges with runtime control, input injection and screenshots (hi-godot, godot-mcp-pro, satelliteoflove). The newer ones are where active development happens.
- Only a few servers offer 3D-specific affordances beyond adding nodes: computed AABBs and visibility, camera and lighting setup, GridMap, MeshLibrary export. satelliteoflove's `godot_scene3d` is the clearest attempt to give the model spatial ground truth instead of relying on screenshots alone.
- Several servers hand the agent arbitrary code execution in the editor or game (`godot_exec`, execute_code). hi-godot warns about this explicitly.

### Gaps
- I could not verify Coding-Solo's supported Godot versions beyond the 4.4+ UID note, and I could not confirm whether Coding-Solo is still maintained after April 2026.
- GDAI MCP pricing could not be verified because gdaimcp.com was not fetched.
- I found no independent comparative benchmark of these servers.

## What concrete workflows do people describe?

### Takeaway
Typical setups:
- A coding agent (usually Claude Code, sometimes Codex or Cursor) with an AGENTS.md/CLAUDE.md that pins the Godot version and rules.
- Headless Godot as the main check: import, script parsing (`--check-only`), and GUT/gdUnit4 tests.
- Screenshots for visuals, taken through an editor-bridge MCP or `xvfb-run` because true `--headless` can't render.
- Optionally, AI 3D asset generation (Tripo, Blender scripted via Python).

Harnesses have become thinner over time as models improved.

### Cited Findings
**Godogen (htdt/godogen, Claude Code/Codex/Antigravity skills)** — [README](https://github.com/htdt/godogen)
- It has two skills. `engine-guide` covers Godot (C# or GDScript), Bevy, Babylon.js, three.js and HTML: how to choose, a project sketch, "headless capture to screenshots and video", and engine traps that fail silently. `asset-gen` covers images and sprites (GPT-Image-2.6), textured 3D, rigged and animated humanoids, SFX and voice, plus Blender for exact 3D work.
- Install with `npx skills add htdt/godogen` (into `.agents/skills/`, linked from `.claude/skills/`).
- The README's history: earlier versions graded screenshots against a reference image with Gemini and bundled "an 828-line GDScript reference and 860 Godot class pages". These, along with the planning, architecture, sub-agent and test-harness stages, were removed "as models improved". The current version leaves checking to the agent.
- Local 3D asset generation needs an NVIDIA GPU; Tripo is the paid route. The demos are dated March 14, 2026.
- A search summary of the Show HN thread says generated code was C# targeting .NET 9, 3D models came from Tripo3D, and commenters named rigging, 3D asset pipelines and especially animation as the remaining gaps (snippet only). — [Show HN](https://news.ycombinator.com/item?id=47400868)

**Godot-Director (Freakling, formerly Claude4Godot)** — [README](https://github.com/Freakling/Claude4Godot)
- `AGENTS.md` holds project facts, layout, an architecture table, ownership rules and project rules. `CLAUDE.md` imports `AGENTS.md`.
- One gate, `bash tools/check.sh`, runs six steps: gitleaks; Godot's import pass; loading every script, scene and resource plus the `tests/**/test_*.gd` suite; a scan of output for errors; an optional headless smoke playthrough; and a project-specific hook. Exit codes: 0 pass, 1 fail, 3 can't run.
- Tests run in parallel headless Godot processes. Autoplay checks catch engine errors, softlocks, orphan nodes and slow steps.
- A `builder` subagent works in a fresh context for each item. Models are sized per item: XS/S to Haiku, M to Sonnet, L/XL to Opus. Hooks run the check before a turn ends and block risky git commands.
- Godot 4.5+, GDScript only. Saves are JSON, not Resources, "because Resources can run scripts when loaded".
- No 3D-specific tooling.

**Other workflow repos and guides**
- msveshnikov/claude-game-pipeline: a Claude Code plugin that goes from ChatGPT concept art → Blender (Python) → Godot 4 → Windows, Web and Android builds. — [GitHub](https://github.com/msveshnikov/claude-game-pipeline)
- slobdell/game-foundation: a Godot 4 starter kit for kids making 3D games with Claude. Claude makes git save points, and Godot is downloaded into the project folder. — [GitHub](https://github.com/slobdell/game-foundation)
- A vendor tutorial: Claude Code writes GDScript, Tripo CLI makes 3D assets, a Godot MCP server lets Claude inspect and run the project, and CLAUDE.md holds memory across sessions. It suggests Jolt physics (built in since 4.4) and NavigationRegion3D/NavigationAgent3D for enemies (snippet only, Tripo-affiliated). — [top3d.ai](https://www.top3d.ai/learn/claude-godot-mcp-3d-game); [Tripo "Red Scarf" tutorial](https://www.tripo3d.ai/tutorials/the-red-scarf-claude-code-tripo-godot)
- hibi/godot-claude-kit: "Claude Code skills that make Claude actually run, test and verify a Godot 4 project instead of trusting exit codes." — [GitHub](https://github.com/hibi/godot-claude-kit)
- MindsMaster/godot-claude-code-skills: points the agent to built-in nodes, resources and settings across 2D, 3D, UI, shaders and headless tests. — [GitHub](https://github.com/MindsMaster/godot-claude-code-skills)
- hi-godot/save-system-godot-claude was "Built with Claude Code via the godot-ai MCP plugin". — [GitHub](https://github.com/hi-godot/save-system-godot-claude)

**Headless testing and screenshot loops**
- `--headless` uses a dummy renderer, so the viewport has no image to read, and a script waiting for a drawn frame never finishes. The workaround is a virtual display, e.g. `xvfb-run -a godot --path . -s tools/screenshot.gd -- res://main.tscn shot.png` (snippet only). — [openredsoftware blog](https://www.openredsoftware.com/blog/godot-screenshot-command-line/)
- GdUnit4 v7 runs headless by default and supports 3D scenes, with three known exceptions that need a display. v6 needed `--ignoreHeadlessMode` and otherwise exited with code 103 (snippet only). — [gdUnit4-action issue #129](https://github.com/godot-gdunit-labs/gdUnit4-action/issues/129); [gdUnit4Net issue #549](https://github.com/godot-gdunit-labs/gdUnit4Net/issues/549)
- shohu/godot-ai-test is an "AI-First Game Testing Framework for Godot 4.x — GDScript tests, screenshot comparison, JSON output for LLM workflows" on top of GUT/gdUnit4. — [GitHub](https://github.com/shohu/godot-ai-test)
- GUT (bitwes/Gut) has 2,817 stars and was last pushed 2026-08. — [GitHub search](https://github.com/bitwes/Gut)
- Devcontainer images bundle Godot (standard and .NET) with gdtoolkit (gdlint/gdformat) for agent use. — [hsz1273327/devcontainer-godot](https://github.com/hsz1273327/devcontainer-godot)
- Validate generated scripts with the parser: `godot --headless --path <proj> --check-only --script res://player.gd`. Some Godot 3 calls pass this check and fail only at runtime (snippet only, vendor blog). — [ai-game.dev](https://ai-game.dev/blog/best-ai-for-godot-gdscript)
- Automated playtesting through simulated input, bots and MCP servers (snippet only, vendor blog). — [ziva.sh](https://ziva.sh/blogs/godot-automated-playtesting)

**.tscn/.tres handling**
- The "Agent Tools" listing in the Godot Asset Library describes `.tscn`, `.tres` and `project.godot` as formats that can "fail silently when AI agents edit them as plain text" because of UIDs, sub-resource IDs and signal connection blocks (snippet only). — [Godot Asset Library](https://godotengine.org/asset-library/asset/5070)
- An HN commenter "struggled with LLMs that like to generate non-unique uids" (snippet only). — [HN](https://news.ycombinator.com/item?id=47146712)
- A GitHub issue says AI "hallucinates fake UIDs or deletes scene dependencies", leaving broken `uid://` links. — [frkntlr/aegis #182](https://github.com/frkntlr/aegis/issues/182)
- A Godot 4.7.2 tool wrote `.tscn` headers with UIDs never registered in ResourceUID, causing warnings and a fallback to the text path. — [saworbit/didi #379](https://github.com/saworbit/didi/issues/379)
- One project mandates that engine files be edited only through gdmcp, with UID tracking. — [Brothertown-Language issue #31](https://github.com/Brothertown-Language/mukunum-akisuwok-mayuk/issues/31)
- Moved files can still load via the UID, which hides a broken path until the UID cache is rebuilt. The author's fix was to give agents linters (snippet only). — [dev.to/flansee](https://dev.to/flansee/ai-agents-keep-breaking-my-game-projects-so-i-gave-them-linters-24d0)
- Qb-Lab/godot-agent-skills: "safe .tscn/.tres surgery that won't break resource UIDs, Godot 3→4 API guards that stop yield/instance() hallucinations". — [GitHub](https://github.com/Qb-Lab/godot-agent-skills)
- The godot-mcp-pro author wrote about checkpoints for AI edits ("Ctrl+Z is not enough") (snippet only). — [dev.to/y1uda](https://dev.to/y1uda/ctrlz-is-not-enough-building-checkpoints-for-ai-edits-in-the-godot-editor-3ibk)

### Inferences
- The common feedback loop is: write code or scenes → headless import plus `--check-only` → GUT/gdUnit4 headless tests → run the game and read logs → screenshot (via editor bridge or xvfb) for visual or 3D checks. For 3D, screenshots alone are a weak signal, which is why some tools add engine-computed AABB and visibility data and deterministic time-stepping.
- Most sources prefer that scenes be created through the engine (editor-API MCP tools or a GDScript that builds and saves a scene) over hand-writing `.tscn`. This matters most for UIDs and sub-resource IDs.
- Godogen's removal of its bundled docs and screenshot-QA stage suggests frontier models of 2026 need less scaffolding. That is one project's account, not a measured result.

### Gaps
- I could not read Reddit, the Godot forum or the HN thread directly, so firsthand user accounts of 3D screenshot loops are underrepresented.
- I found no concrete reports of how well agents compose 3D scenes (camera framing, lighting, scale errors); search returned only tool descriptions.

## How well do LLMs know Godot 4 vs Godot 3 APIs, and how do people mitigate outdated knowledge?

### Takeaway
The persistent complaint is that models emit Godot 3 code: `yield`, `rand_range`, `move_and_slide(velocity, UP)`, `instance()`, `File`/`Directory`. The causes cited are Godot 3-heavy training data. In 2026 vendor tests the problem looks much reduced in frontier models, though the evidence conflicts. Mitigations: pin the version in AGENTS.md, validate with Godot 4's parser and tests, use version-matched doc MCP tools or skills, and keep scripts strictly typed.

### Cited Findings
- Common errors: `rand_range` split into `randf_range`/`randi_range`; `yield()` replaced by `await`; `Directory` and `File` removed; `move_and_slide(velocity, Vector2.UP)` is Godot 3 syntax that fails in 4 (snippet only). — [ai-game.dev](https://ai-game.dev/blog/best-ai-for-godot-gdscript); [dev.to/ziva "7 Godot 4 API calls"](https://dev.to/ziva/7-godot-4-api-calls-your-ai-assistant-still-gets-wrong-3ep6)
- Training data overrepresents Godot 3 tutorials (snippet only). — [godotlearning.com](https://godotlearning.com/blog/ai-write-gdscript-llm-godot); [gamedevaihub](https://gamedevaihub.com/how-to-use-ai-with-godot/)
- Ziva (a vendor) tested 150 answers and reportedly found 0 Godot 3 API errors. It also reportedly found that adding the version to the prompt made no measurable difference. The summary names a model I can't verify, so treat this cautiously. Snippet only; the full text could not be fetched. — [ziva.sh](https://ziva.sh/blogs/chatgpt-godot-3-code); [dev.to mirror](https://dev.to/ziva/why-does-chatgpt-keep-giving-me-godot-3-code-we-tested-150-answers-58b7). This conflicts with the anecdotes above.
- Advice to state the exact version ("Godot 4.7, GDScript"), paste the scene tree, and list what not to use (snippet only, vendor). — [ai-game.dev](https://ai-game.dev/blog/best-ai-for-godot-gdscript)
- A vendor roundup claims Claude Opus led in mid-2026 and was least likely to mix in Godot 3 syntax. This is not independent (snippet only). — [summerengine.com](https://www.summerengine.com/blog/best-llm-for-godot); [summerengine "best AI for GDScript"](https://www.summerengine.com/blog/best-ai-for-gdscript)
- Doc-in-context tools:
  - satelliteoflove's `godot_docs` fetches docs matched to the editor's version. — [GitHub](https://github.com/satelliteoflove/godot-mcp)
  - Nihilantropy/godot-mcp-docs is a docs-only MCP (75 stars, last push 2025-07). — [GitHub](https://github.com/Nihilantropy/godot-mcp-docs)
  - godot-mcp-pro includes a class reference tool. — [GitHub](https://github.com/youichi-uda/godot-mcp-pro)
  - spardanviro/Godot_AI (a C++ editor module for 4.7) has "on-demand API docs". — [GitHub](https://github.com/spardanviro/Godot_AI)
  - Godogen once bundled 860 class pages and later dropped them. — [GitHub](https://github.com/htdt/godogen)
- A pre-registered check by munimtechnologies tests whether GDScript examples in Godot agent skills on skills.sh pass Godot 4's own check. This suggests that skill packs can themselves contain bad code. — [GitHub](https://github.com/munimtechnologies/godot-skill-check)
- Godot's project stance (context for "official" AI support): the Foundation bans autonomous-agent or "vibe-coded" contributions to the engine and requires disclosure of AI use. This is about engine contributions, not games made with Godot. Reported around mid-2026; the sources disagree on the date. — [PC Gamer](https://www.pcgamer.com/gaming-industry/open-source-game-engine-godot-will-no-longer-accept-ai-authored-code-contributions-we-cant-trust-heavy-users-of-ai-to-understand-their-code-enough-to-fix-it/); [Game Developer](https://www.gamedeveloper.com/business/godot-to-ban-almost-all-ai-coding-contributions); [Cinevva, 2026-07-14](https://app.cinevva.com/news/2026-07-14-godot-bans-ai-contributions)

### Inferences
- The pinned version and AGENTS.md rules are cheap but may matter less with 2026 frontier models. Most of the reliability comes from machine-checkable feedback: Godot 4's parser, headless tests, and runtime error logs.
- There is no official Godot llms.txt or official Godot MCP. Given the Foundation's stance on AI contributions, an official one seems unlikely soon (speculative).

### Gaps
- I found no evidence that docs.godotengine.org publishes an llms.txt. I also found no Context7 coverage details for Godot.
- I found no independent, non-vendor benchmark of Godot 4 API accuracy across models.

## GDScript vs C# for AI-assisted development – what do people report?

### Takeaway
There is no rigorous comparison. Most agent tooling and skill packs default to GDScript (typed GDScript is encouraged). C# is supported by the larger MCPs and was Godogen's original choice. The arguments for C# are compile-time errors and models' deep C# knowledge. The arguments against are an extra build step that MCPs must expose separately, .NET editor requirements, and export limits on mobile and web.

### Cited Findings
- Godogen's early version generated C# targeting .NET 9 (snippet only, from the HN summary). The current README offers "Godot (C# or GDScript)" and leaves the choice to the agent and user without giving a rationale. — [Show HN](https://news.ycombinator.com/item?id=47400868); [README](https://github.com/htdt/godogen)
- Godot-Director is GDScript-only on Godot 4.5+. — [README](https://github.com/Freakling/Claude4Godot)
- hi-godot/godot-ai can write, patch and outline `.cs` files, but C# needs a .NET-enabled editor and "builds must be run separately to see compiler errors". — [README](https://github.com/hi-godot/godot-ai)
- godot-mcp-pro has a C# build tool. It needs the .NET SDK, version 8+ for Godot 4.4–4.7 and 10+ for 4.8. — [README](https://github.com/youichi-uda/godot-mcp-pro)
- tugcantopaloglu and beckettlab advertise both GDScript and C#. IvanMurzak's Godot-MCP is written in C#. — [tugcantopaloglu](https://github.com/tugcantopaloglu/godot-mcp); [beckettlab](https://github.com/beckettlab/beckett-godot-mcp); [IvanMurzak](https://github.com/IvanMurzak/Godot-MCP)
- C# errors arrive as build errors with file, line and code (e.g. CS0266), and the game won't start until they are fixed. GDScript type hints are optional, and some mistakes show up only when the line runs. GDScript iterates faster because there is no recompile (general comparisons, not AI-specific). — [strayspark.studio](https://www.strayspark.studio/blog/gdscript-vs-csharp-godot-2026-choosing-scripting-language); [pilvimaa.fi](https://pilvimaa.fi/gdscript-vs-c-in-godot-which-language-should-you-use/); [Moonjump forum](https://moonjump.com/forum/coding/gdscript-vs-c-in-godot-4-for-a-mid-size-project-has-anyone-switched-mid-project-49590a)
- C#-to-GDScript calls go through strings, with no compile-time checking. — [DeepWiki on godot-docs cross-language scripting](https://deepwiki.com/godotengine/godot-docs/4.2.3-cross-language-scripting)
- Godot 4 C# export limits on Android, iOS and web are documented for earlier 4.x. This may be outdated, since later 4.x releases added mobile support; verify against current docs (snippet only). — [ziva.sh GDScript vs C#](https://ziva.sh/blogs/gdscript-vs-csharp)
- Shahriar Labs sells a "Godot-Skill" for type-safe GDScript. — [shahriarlabs.com](https://shahriarlabs.com/blog/skills-godot-skill/)

### Inferences
- For agent loops, typed GDScript plus `--check-only` and headless tests gives a fast loop with no build step. C# gives stricter compile errors but needs `dotnet build` wired into the loop and a .NET editor. Neither is clearly better for agents; GDScript is the ecosystem default for Godot-specific agent tooling.
- For a 3D project targeting web export, C# export limits (if still present) would favor GDScript.

### Gaps
- I found no Reddit or forum threads, readable within this session, that directly compare GDScript and C# accuracy with AI agents. I found no data on error rates by language.
