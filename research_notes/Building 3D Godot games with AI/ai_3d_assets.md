# AI 3D Asset Generation for Godot Games: Tools, Pipelines, Problems, Licensing, Policy (as of Dec 2026)

> Method note: research done 2026-12-19 using web search plus a few page fetches. Fetches of `docs.godotengine.org` and `ziva.sh` were **blocked by the session network**, so Godot-doc and Ziva claims below come from search-result summaries, not full pages. Many sources are **vendor blogs** (Tripo, Meshy, 3D AI Studio, Ziva, Oryn, Hatchery3D, Ludo, etc.) that compare products and rank their own first. Read them as marketing. Prices and plans change often, and sources disagree on them; the disagreements are flagged below.

## Q1: Which tools are most used for Godot 3D asset generation; outputs, quality, pricing, license terms?

### Takeaway
The tools that come up again and again for Godot are hosted generators: **Meshy, Tripo, Hyper3D Rodin, and Hunyuan3D** (through Tencent Cloud or fal.ai). The open-weight options are **TRELLIS.2 (MIT)**, **Hunyuan3D 2.1** (open, but restricted by territory) and **Stable Fast 3D / SPAR3D** (free below $1M annual revenue). Free tiers usually carry attribution or IP strings, and paid tiers grant commercial rights. GLB/glTF is the standard handoff format.

### Cited Findings
**General / format**
- Godot recommends glTF 2.0, so GLB is the usual export. OBJ has no skinning, animation or PBR materials. Godot treats 1 unit as 1 meter, while generated models often arrive at an arbitrary size with the pivot in the middle. — [3D AI Studio, "Best AI Tools for Godot in 2026"](https://www.3daistudio.com/blog/best-ai-tools-for-godot-2026); [Ziva, "How to generate 3D models for Godot with AI"](https://ziva.sh/blogs/godot-ai-3d-models) (search summary)
- Vendor and comparison roundups for games consistently list **Tripo, Meshy, Rodin and Hunyuan3D** as the main four. — [AI Game Dev comparison](https://ai-game.dev/blog/best-ai-3d-model-generators-for-games); [Oryn, Meshy vs Tripo vs Hunyuan 3D vs Rodin](https://oryn.dev/blog/meshy-vs-tripo); [Hatchery3D, Tripo vs Meshy (2026)](https://hatchery3d.com/blog/tripo-vs-meshy)

**Meshy**
- Free plan: 100 credits a month, no credit card. Outputs are licensed **CC BY 4.0**, so commercial use is allowed with attribution to Meshy. — [Meshy docs: Pricing and credits](https://docs.meshy.ai/webapp/pricing); [Meshy help: Can I use Meshy assets commercially](https://intercom.help/meshy/en/articles/16102098-can-i-use-meshy-assets-commercially)
- Paid plans: the license type is "Private" and "you own all assets you create". Free users "are also welcome to sell the models" but are asked to credit Meshy on the commercial page. — [Meshy Pricing](https://meshy.ai/pricing)
- Plan names conflict between sources. Meshy's docs list Free/Pro/Studio/Enterprise, while a third-party review lists Free/Pro/Premium/Ultra/Studio. One comparison puts Pro at about $20 a month. — [Meshy docs](https://docs.meshy.ai/pricing); [toolradar](https://toolradar.com/tools/meshy/pricing); [3D AI Studio](https://www.3daistudio.com/blog/best-ai-tools-for-godot-2026)
- Meshy markets free Godot 4 assets and use cases. — [Meshy: Free Godot Assets](https://www.meshy.ai/use-cases/free-game-assets/godot)

**Tripo (VAST)**
- Free plan: 200 credits a month, no card. Tripo's product docs say free-plan outputs **require attribution and the IP belongs to Tripo**. All paid plans include full commercial rights. — [Tripo product docs: pricing/credits](https://www.tripo3d.ai/product-doc/getting-started/pricing-credits)
- **Sources conflict:** a Tripo blog calls the free tier CC BY 4.0 (commercial use allowed with attribution), but third-party guides and comparisons say the free tier is non-commercial only. — [Tripo blog: commercial use](https://www.tripo3d.ai/blog/commercial-use-ai-3d-models); [costbench free plan](https://www.costbench.com/software/ai-3d-generation/tripo-ai/free-plan/); [Hatchery3D](https://hatchery3d.com/blog/tripo-vs-meshy)
- The pricing page snippet shows 200 free credits for up to 8 models, plus a 1-day trial of "Smart Mesh". Reported paid prices disagree: Pro at $19.90 a month for 3,000 credits, or $20 a month, with Max at $90 a month and Team at $110 per user per month. — [Tripo pricing](https://tripo3d.ai/pricing); [toolradar](https://toolradar.com/tools/tripo-ai/pricing); [costbench](https://www.costbench.com/software/ai-3d-generation/tripo-ai/)
- API cost reported as "$1 = 100 credits; 10–50 credits a model". — [Ziva, via search summary](https://ziva.sh/blogs/godot-ai-3d-models)
- Tripo lists plugins for Blender, 3ds Max, Unity, Unreal, Maya, Cocos, **Godot**, ZBrush, MetaTailor and Roblox. — [Tripo game-dev use case](https://www.tripo3d.ai/use-cases/ai-3d-model-generator-for-game-developers)

**Hyper3D Rodin (Deemos)**
- **Rodin Gen-1 and Gen-2 were shut down on December 15, 2026**, replaced by Gen-2.5 variants. Mesh options combine quad or triangle with a face count: quad 4K–50K, triangle 2K–500K (default). — [Scenario help: Rodin Hyper3D essentials](https://help.scenario.com/articles/6155258011-rodin-hyper3d-models-the-essentials)
- Pricing comes only from third parties and is inconsistent: about $0.75 per base Gen-2 generation (0.5 credits at $1.50 per credit), or $0.40 per generation on Runware. — [Picassoia](https://blog.picassoia.com/rodin-gen-2-pricing-api-settings-and-alternatives-for-image-to-3d); [Runware](https://runware.ai/collections/family-rodin); official page with no figures captured: [hyper3d.ai/pricing](https://hyper3d.ai/pricing)
- Blender-MCP ships a free trial key for Hyper3D with a limited number of generations per day. You can bring your own key from hyper3d.ai or fal.ai. — [blender-mcp README](https://github.com/ahujasid/blender-mcp)

**Hunyuan3D (Tencent)**
- **The open weights are 2.1**; the 3.0/3.1 models are API-only. Third-party price for a textured PBR model on Tencent Cloud: about 35 credits, roughly $0.51–$0.70, with 200 free credits. Another aggregator lists 3.0 at 40 credits and 3–4 minutes. — [startupik cost per usable asset](https://startupik.com/ai-3d-model-generation-cost-per-usable-asset/); [3D AI Studio models](https://www.3daistudio.com/Models)
- **License: the Territory excludes the EU, UK and South Korea.** Section 5.c also bars using or distributing *outputs* outside the Territory. A separate license is needed above 1M MAU. — [Hunyuan3D-2.1 LICENSE (HF)](https://huggingface.co/tencent/Hunyuan3D-2.1/blob/main/LICENSE); [Contrast3D on EU restriction](https://www.contrast3d.com/blog/hunyuan3d-licencia-union-europea/); [respawnstack](https://respawnstack.com/tools/hunyuan3d)
- Hosted on fal.ai. — [fal.ai Hunyuan3D v2](https://fal.ai/models/fal-ai/hunyuan3d/v2)

**TRELLIS.2 (Microsoft)**
- Model released under the **MIT License**. Code is also MIT, but some dependencies such as nvdiffrast have separate terms. — [HF microsoft/trellis.2-4b](https://huggingface.co/microsoft/trellis.2-4b); [NVIDIA NIM model card](https://build.nvidia.com/microsoft/trellis.2/modelcard)
- Conflict: one guide warns that the bundled background remover is non-commercial and advises supplying a pre-cut image. NVIDIA lists BiRefNet as MIT. — [NVIDIA model card](https://build.nvidia.com/microsoft/trellis.2/modelcard); [creativeainews open-source roundup](https://www.creativeainews.com/articles/best-open-source-ai-3d-models-2026/)

**Stable Fast 3D / SPAR3D (Stability AI)**
- Stability AI Community License: free for research, non-commercial and commercial use under **$1M annual revenue**. Above that, an Enterprise license is required. SPAR3D is gated behind a license agreement. — [SF3D model card](https://huggingface.co/stabilityai/stable-fast-3d/blob/refs%2Fpr%2F8/README.md); [SPAR3D HF](https://huggingface.co/stabilityai/stable-point-aware-3d)

**Aggregators**
- **Scenario** offers 50 free daily credits and a Starter plan at $15 a month. Through a Godot dock it can call Rodin, Meshy, Tripo and Hunyuan 3D. — [Ziva / search summary](https://ziva.sh/blogs/godot-ai-3d-models)

### Inferences
- **For a team in the EU or UK, Hunyuan3D, whether self-hosted 2.1 or outputs used outside the Territory, is legally risky.** TRELLIS.2 (MIT) is the cleanest permissive local option. SF3D is fine for small indies under $1M revenue.
- Assets from free tiers (Meshy CC BY, Tripo attribution/IP-retained) should not go into a shipped game without paying or crediting the tool. Paying for one month during asset production is the common way to get clean rights.
- Quality rankings come almost entirely from vendor blogs. No independent benchmark was found.

### Gaps
- **Luma Genie, CSM (Common Sense Machines), Hi3D, Sloyd and others:** no current (2026) sourced data was collected on pricing or licenses.
- No official Hyper3D or Tencent Cloud price list was captured. Rodin Gen-2.5 pricing and license specifics are unknown.
- No independent quality benchmark across tools for game-ready output.

## Q2: What pipelines do people describe (image → 3D → Blender cleanup → GLB → Godot; Blender MCP driven by Claude)?

### Takeaway
The dominant pipeline runs: concept image (often itself AI-generated) → hosted image-to-3D (Tripo or Meshy) → Blender for inspection, decimation, scale and pivot fixes → GLB → Godot import with LOD, collision and retargeting. Blender MCP (**ahujasid/blender-mcp**, about 39.9k stars, now "MCP for Blender") lets Claude or other LLMs drive Blender directly. It integrates with Poly Haven, Sketchfab, Poly Pizza, and Meshy/Tripo/Rodin/Hunyuan3D generation, which turns Blender into an LLM-controlled asset hub.

### Cited Findings
- Tripo's own tutorial describes the flow Tripo → Blender → Godot playable prop. — [Tripo blog: Tripo to Godot](https://www.tripo3d.ai/blog/tripo-blender-godot-playable-prop)
- Recommended workflow from one guide: generate in Tripo, inspect and reduce polygon count in Blender, then drop into Godot. Use placeholder models first and swap in the finished generated assets later. Compare the same reference image across the Meshy and Tripo free tiers in Blender before committing. — [Ziva](https://ziva.sh/blogs/godot-ai-3d-models) / [dev.to mirror](https://dev.to/ziva/how-to-generate-3d-models-for-godot-with-ai-40f5) (search summaries)
- **blender-mcp features:** two-way socket between LLM and Blender; create, modify and delete objects; material control; arbitrary Blender Python execution; viewport, render and wireframe screenshots so the AI can inspect its work; Poly Haven HDRIs, textures and models (CC0, no key); Sketchfab search and import (API key); Poly Pizza (about 10,600 low-poly models, many CC-BY); AI 3D generation via **Meshy, Tripo, Hyper3D Rodin, Hunyuan3D**; World Labs Atlas Gaussian-splat worlds (Blender 5.3+); images and video via fal.ai; RenderBoy cloud rendering; and a paid "Premium" tier that supplies generation without your own keys. — [GitHub ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp)
- blender-mcp setup: `uvx mcp-for-blender setup`, or the install script. Prerequisites are Blender 3.0+, Python 3.10+ and uv. Supported clients: Claude Desktop, Claude Code, Codex, Cursor, VS Code, OpenCode, Antigravity, Windsurf. The license changed from MIT (≤2.3.4) to **GPL-3.0 at 2.4.0**. The PyPI name changed from `blender-mcp` to `mcp-for-blender`. Older guides use `claude mcp add blender uvx blender-mcp`. — [GitHub README](https://github.com/ahujasid/blender-mcp); [mcpservers.org listing](https://mcpservers.org/servers/ahujasid/blender-mcp)
- blender-mcp limitations: `execute_blender_code` runs arbitrary Python ("ALWAYS save your work"). The socket has no authentication or encryption. Safe mode is optional. Poly Haven downloads freeze the UI. Only one MCP client should run at a time. Complex tasks need to be split into steps. Telemetry is collected by default unless `DISABLE_TELEMETRY=true`. — [GitHub README](https://github.com/ahujasid/blender-mcp)
- Deemos maintains a fork of blender-mcp with Rodin integration. — [DeemosTech/blender-mcp-rodin-integration](https://github.com/DeemosTech/blender-mcp-rodin-integration)
- Community GitHub work: a "pipeline3d" PR adds a stdlib-only client for Tripo, Meshy and Rodin covering generate, poll, download, auto-rig, animate, through to Godot 4. A "godot-ai" PR adds Meshy and Tripo REST tools (`asset_generate`, `asset_job`, `asset_pipeline`) inside a Godot project. **Both were tested only with fakes or mocks, not real generations.** — [sphilius/game-dev-starter-kit PR #1](https://github.com/sphilius/game-dev-starter-kit/pull/1); [arche578/godot-ai PR #20](https://github.com/arche578/godot-ai/pull/20) (search summaries)
- Godot animation pipeline: import the character "As Scene" and the animation source "As AnimationLibrary", give both the same BoneMap and SkeletonProfileHumanoid, and the animation retargets. — [Godot blog: Animation retargeting in Godot 4.0](https://godotengine.org/article/animation-retargeting-in-godot-4-0/)

### Inferences
- In an agentic Claude-driven pipeline, Claude orchestrates Blender through MCP: it generates or fetches the asset, cleans it with Python (decimate, apply scale, set origin, rename for Godot suffixes) and exports GLB into the Godot project folder, where Godot auto-imports it. This is a reasonable synthesis of the tools' features. No end-to-end case study was sourced.

### Gaps
- No primary Reddit or YouTube creator case studies were retrieved (searches surfaced vendor content). Real-world adoption numbers are unknown.

## Q3: Main technical problems (topology, UVs, baked lighting, scale, rigging) and fixes

### Takeaway
AI meshes typically come out as dense, messy triangle soup with auto-generated UVs, lighting baked into the albedo, and arbitrary scale, pivot and orientation. The accepted fix order is: non-manifold cleanup → decimate (keeps UVs/textures) or retopo (needs a rebake from the original high-poly) → UV → texture → apply transforms → export GLB. Godot's importer then covers LODs, shadow meshes, collision (name suffixes) and humanoid retargeting. A bad silhouette or invented back side calls for regenerating, not repairing.

### Cited Findings
- Fix order: check for non-manifold geometry → retopology or polygon reduction → UV unwrap → texture → export. Retopology invalidates UVs, so keep the original high-poly as a bake source and rebake diffuse, normal and roughness. — [triverse troubleshooting](https://triverse.ai/blog/ai-3d-generation-troubleshooting); [vi3w Blender cleanup guide](https://vi3w.in/guides/clean-up-ai-generated-3d-model); [neural4d Blender retopology](https://blog.neural4d.com/user-guide/blender-retopology-ai-3d-models/)
- Decimation reuses the existing UVs and textures and holds up until the triangles get coarse relative to the texture detail. Quad remeshing needs new UVs and a bake. — [Voyager: decimate, remesh or regenerate?](https://voyager.so/blog/ai-retopology)
- **Silhouette is not fixable.** If the proportions or the invented back side are wrong, regenerating with better input beats repair. — [Voyager](https://voyager.so/blog/ai-retopology); [Tripo: common failure modes](https://www.tripo3d.ai/blog/explore/common-failure-modes-of-ai-3d-generators-and-fixes)
- Lighting baked into AI textures is a known issue. Check the UVs and remove painted-in lighting, or infer or regenerate PBR maps instead of trusting the AI albedo. — [dev.to practical guide](https://dev.to/anitahenry2/ai-generated-3d-models-a-practical-guide-to-creating-evaluating-and-using-them-3636); [assethub troubleshooting](https://assethub.io/blog/3d-generation-troubleshooting)
- Engine import checklist: axis orientation and unapplied transforms differ between generator, DCC and engine, which causes sideways or upside-down imports. Also check material slots, normals and colliders. — [OurCodeWorld: AI 3D assets for game engines checklist (incl. Godot)](https://ourcodeworld.com/articles/read/4297/ai-3d-assets-for-game-engines-fbx-glb-unity-unreal-godot-checklist)
- Scale and pivot: Godot uses 1 unit = 1 m, and generators output arbitrary sizes with a centered pivot. — [3D AI Studio](https://www.3daistudio.com/blog/best-ai-tools-for-godot-2026)
- Retopo and UV services have input caps. One provider limits retopology input to 60 MB and UV unwrap to under 30,000 faces. — [geniemesh / search summary](https://geniemesh.com/fix-ai-mesh-topology.html)
- Rodin lets you request quad output (4K–50K faces) or a triangle budget (2K–500K) at generation time, which reduces later cleanup. — [Scenario help](https://help.scenario.com/articles/6155258011-rodin-hyper3d-models-the-essentials)
- **Godot importer:** "Generate LODs" creates lower-detail variants for distance rendering (disable it for meshes rarely seen from afar). "Create Shadow Meshes" welds vertices to cut shadow bandwidth. — [Godot docs 4.7: Import configuration](https://docs.godotengine.org/en/4.7/tutorials/assets_pipeline/importing_3d_scenes/import_configuration.html)
- **Godot retargeting:** set a BoneMap with SkeletonProfileHumanoid on the Skeleton3D; it auto-maps, and you can map manually where needed. The preset expects a **T-pose facing +Z**; A-pose models need the rest-fix import option. — [Godot docs: Retargeting 3D Skeletons (4.4–4.7)](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/retargeting_3d_skeletons.html)
- **Rigging/animation tools:** Mixamo auto-rigs only bipedal humanoids. Meshy rigs non-humanoids and generates motion from text. AccuRIG is free (one-mesh limit). Armature provides free AI skin weights. DeepMotion turns video into motion (human). Ludo.ai exports seven bone-naming conventions **including Godot**. afk.ai rigs animals with GLB export to Godot. Nira exports animated GLB/glTF for Godot. **All of these come from vendor-written comparisons.** — [Ludo.ai auto-rigging compare](https://ludo.ai/compare/best-ai-auto-rigging-tools); [Meshy blog: Mixamo alternatives](https://www.meshy.ai/blog/mixamo-alternative); [Meshy: best AI auto-rigging](https://www.meshy.ai/blog/best-ai-auto-rigging-tool); [afk.ai](https://afk.ai/mixamo-alternative-for-animals); [Nira](https://niraanimates.com/blog/mixamo-alternatives)

### Inferences
- For Godot humanoids, the practical path is: auto-rig (Meshy, Tripo, Mixamo or AccuRIG) in a T-pose → GLB → SkeletonProfileHumanoid retarget → share AnimationLibraries across characters.
- Collision for AI props: generate a simplified convex hull, or use Godot's `-col`/`-colonly`/`-convcolonly` name suffixes on a hand-made low-poly proxy. This is standard Godot practice, but the suffix docs fetch was blocked (see Gaps).

### Gaps
- Godot node-name suffix docs (`-col`, `-convcolonly`, `-noimp`, `-navmesh`, etc.) could not be fetched because `docs.godotengine.org` was blocked. Verify them against the official "Node type customization using name suffixes" page.
- No sourced polycount targets specific to Godot (e.g., per-prop triangle budgets) were found.
- Video-to-mocap tools (Rokoko Vision, Move.ai, Plask, QuickMagic) returned no current sourced data.
- No sourced 2026 data was collected on AI PBR texture generators (Meshy AI Texturing, StableProjectorz, Substance 3D AI features, Poly/withpoly, etc.).

## Q4: Godot plugins that call 3D generation APIs directly in-editor

### Takeaway
Yes. **Tripo's official Godot plugin** (v0.02, Godot 4.4+) generates from text or image inside the editor and adds a Node3D to the scene. **Scenario for Godot** offers a dock for Rodin, Meshy, Tripo and Hunyuan. A **Hyper3D Rodin plugin** works alongside the Rodin web page. **Meshy's official plugin** is mainly an import bridge, and its one-click DCC Bridge needs Meshy Pro. Several DIY or agent toolkits wrap the REST APIs.

### Cited Findings
- Tripo Godot plugin, v0.02 for Godot 4.4+: generates from text or image through Tripo's API and places the result as a Node3D. Needs an API key and prepaid credits. — [Ziva / dev.to (search summary)](https://dev.to/ziva/how-to-generate-3d-models-for-godot-with-ai-40f5); Tripo lists a Godot plugin on [Tripo game-dev page](https://www.tripo3d.ai/use-cases/ai-3d-model-generator-for-game-developers)
- Tripo's DCC Bridge to Godot is on paid plans. — [Ziva search summary](https://ziva.sh/blogs/godot-ai-3d-models)
- Meshy's official plugin adds a Meshy tab in the editor. It is free on the Godot Asset Library and GitHub (Godot 4.4). Generation happens on the Meshy website, and the one-click bridge needs Pro (about $20 a month). Sources disagree on whether any generation happens inside Godot. — [Ziva](https://ziva.sh/blogs/godot-ai-3d-models); [3D AI Studio](https://www.3daistudio.com/blog/best-ai-tools-for-godot-2026)
- Scenario for Godot: an editor dock that uses Rodin, Meshy, Tripo and Hunyuan 3D (50 free daily credits). The Hyper3D Rodin plugin generates from an image with the Rodin webpage open next to Godot. — [Ziva (search summary)](https://ziva.sh/blogs/godot-ai-3d-models)
- Ziva itself is an AI-assistant product for Godot that publishes a "38 tools" roundup. — [Ziva best AI tools for Godot](https://ziva.sh/blogs/best-ai-tools-for-godot-game-engine)
- Third-party Godot-targeted generators exist (PicoBerry, 3D AI Studio). — [PicoBerry](https://picoberry.ai/ai-3d-generator-for-godot); [3D AI Studio](https://www.3daistudio.com/blog/best-ai-tools-for-godot-2026)
- DIY options: the godot-ai PR (Meshy/Tripo REST tools, keys in editor settings or environment variables) and the pipeline3d PR. — [arche578/godot-ai PR #20](https://github.com/arche578/godot-ai/pull/20); [pipeline3d PR](https://github.com/sphilius/game-dev-starter-kit/pull/1)

### Inferences
- The in-editor plugins are young (Tripo at v0.02). Many devs still go through Blender (or Blender MCP), because cleanup has to happen before Godot import anyway.

### Gaps
- The Godot Asset Library pages could not be verified directly (download counts, last update dates).

## Q5: Platform/store policies (Steam, itch.io) and Godot community attitudes; also AI audio licensing

### Takeaway
**Steam** (form revised in mid-January 2026) requires disclosure only for AI-generated content that ships to players or appears on the store page; dev-only tools like code assistants are exempt. Steam has no AI tag or filter. **itch.io** auto-tags "AI Generated" or "No AI". Untagged AI assets get de-indexed from browse, and a Nov 3, 2026 update extended filtering to search results. **Godot community** sentiment is notably hostile to low-effort AI content: there is forum pushback on AI asset spam, the engine rewrote its contributor policy in mid-2026 to ban nearly all AI-generated contributions, and Godot Wild Jam disqualifies AI assets.

### Cited Findings
- Steam's revision of January 16 or 17, 2026 (sources differ on the day): dev tools such as code assistants no longer need disclosure. Disclosure is required for shipped AI content (art, audio, dialogue, localisation, marketing assets) and appears in "About This Game". Live-generated AI has extra rules, including an overlay button for reporting. As of Sept 2026 there is no AI tag or filter. — [StraySpark guide](https://www.strayspark.studio/blog/steam-ai-disclosure-rules-2026-indie-developer-guide); [indiepilot](https://indiepilot.dev/guides/steam-ai-disclosure/); [papogames](https://papogames.com/en/blog/steam-ai-disclosure-2026) (secondary sources; verify on Steamworks)
- itch.io: the disclosure system has run since Nov 2024. The answer to the disclosure question sets the "AI Generated" or "No AI" tag automatically. Untagged generative-AI asset packs (even if modified afterwards) are not eligible for browse indexing. — [Engadget](https://www.engadget.com/ai/itchio-marketplace-now-requires-asset-creators-to-disclose-their-use-of-generative-ai-130031999.html); [GameSpot](https://www.gamespot.com/articles/itch-io-now-requires-creators-to-disclose-ai-generated-content/1100-6527920/)
- The Nov 3, 2026 itch.io update extended AI filters to search results and made disclosure mandatory for tabletop, books, comics and soundtracks, with possible delisting for failure to tag. — [gaming.net](https://www.gaming.net/itch-io-expands-ai-disclosure-filters-to-search-results/); [GamesMarket](https://www.gamesmarket.global/itchio-now-requires-gen-ai-content-to-be-tagged-in-all-games-and-asset-packs-711e824843d410eab51fcd9436836294/)
- Godot Forum (Oct 31, 2026): a proposal to disallow topics promoting paid or low-effort assets that are "almost entirely or completely AI-generated" from accounts with no other activity. Moderators framed the thread as not a place to debate AI ethics. — [Godot Forum: surge in AI-generated #Resources topics](https://forum.godotengine.org/t/we-need-to-address-the-surge-in-ai-generated-resources-topics/146164)
- May 2026 forum thread on AI activity in the repo and forums; one reply predicts any AI mention "becomes a warzone". — [Godot Forum open discussion](https://forum.godotengine.org/t/an-open-discussion-on-the-ai-activity-on-the-godot-repo-forums/139516)
- Godot engine contribution policy rewritten to prohibit almost all AI use by contributors: "AI cannot take responsibility…" (The Register, July 1, 2026). Sources differ on scope: a Substack describes it as allowing AI only for menial tasks, with disclosure. — [The Register](https://www.theregister.com/ai-and-ml/2026/07/01/godot-says-bye-bye-ai-bans-vibe-coded-contributions/5265344); [Kotaku](https://kotaku.com/godot-ai-github-code-indie-unity-2000669746); [recognizingpatterns Substack](https://recognizingpatterns.substack.com/p/ai-is-the-worst-at-godot-thats-why)
- Godot Wild Jam bans generative AI content, including third-party AI assets, with disqualification. — [Godot Wild Jam policy](https://godotwildjam.com/news/godot-wild-jams-policy-on-generative-ai/)
- Market signal: in the S&box case, reportedly 24% of Steam reviews cited AI as a point of contention. — [Wikipedia: S&box](https://en.wikipedia.org/wiki/S%26box)
- **Audio:** ElevenLabs markets its SFX as usable "worry-free, with no licensing fees or royalties" and has separate sound-effects terms. Its Eleven Music launched (Aug 2025) as licensed for commercial use. Suno free-tier tracks are non-commercial, and subscribing later doesn't relicense them. Pro and Premier carry commercial licenses, but post-Warner-deal ownership terms and the RIAA litigation add uncertainty. — [ElevenLabs SFX terms](https://elevenlabs.io/sound-effects-terms); [Shelly Palmer on Eleven Music](https://shellypalmer.com/2025/08/elevenlabs-launches-eleven-music/); [licenseorg: AI music licensing 2026](https://licenseorg.com/blog/ai-music-licensing-suno-elevenlabs); [ElevenLabs vs Suno (vendor)](https://elevenlabs.io/blog/elevenlabs-vs-suno)

### Inferences
- A Godot 3D game shipping AI meshes, textures or audio must disclose on Steam and tag on itch. Expect some reputational cost in the Godot and indie community, and exclusion from Godot-centric jams such as Godot Wild Jam.
- Using AI only for dev-time help (e.g., Claude writing GDScript or Blender cleanup scripts) does not need Steam disclosure under the 2026 rules. Shipped AI-generated meshes and textures do.

### Gaps
- No primary Valve Steamworks or itch.io policy page text was fetched; the details come from secondary coverage.
- No quantitative survey of Godot-community sentiment on AI 3D assets (as opposed to code contributions).
- The outcome of the Oct 2026 Godot Forum asset-posting proposal is unknown.
- AI voice tools (ElevenLabs voice and similar) for game dialogue: licensing not researched in depth.
