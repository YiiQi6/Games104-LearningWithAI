# CLAUDE.md

# Games104 Learning Project

This Unity project is used to study Games104 (Pilot Engine) course systematically.Each chapter maps to a subfolder under `Assets/` where corresponding concepts are practiced hands-on.

## Project Identity

- Project root: `D:\UGit\Games104`
- Product name: `Games104`
- Engine: Unity
- MCP: Funplay Unity MCP (`http://127.0.0.1:8765/`)

## Chapter Structure

Each Games104 chapter maps to `Assets/Chapter01/` through `Assets/Chapter22/`. Complete mapping is in the `games104-learning-track` skill.

Scenes, scripts, shaders, and assets for each chapter stay within their folder.

## Rendering & Shader Track

Rendering chapters (Ch04-07, Ch21-22) integrate Games101 fundamentals:

- Unity Shader basics are taught from the ground up alongside Games101 concepts
- Shader files go under the chapter folder, e.g. `Assets/Chapter04/Shaders/`
- Material and shader practice builds from: basic vertex/fragment shaders → lighting models → PBR → advanced effects
- Games101 theory (transform, rasterization, ray tracing, etc.) is referenced and implemented in Unity ShaderLab / HLSL

## Learning Workflow

1. Start a new chapter with `Assets/ChapterXX/` folder
2. Create a minimal scene for that chapter's concepts
3. Implement core code (C# scripts, shaders, etc.) step by step
4. Verify through Play Mode or scene inspection via MCP
5. Write detailed summary to `Assets/ChapterXX/README.md`
6. Append brief summary to `games104-learning-track` skill

## Installed Skills

- `funplay-unity-mcp-workflow` — Unity MCP editing, compiling, inspecting workflow
- `games104-learning` — Hands-on chapter workflow: setup patterns, code templates, shader templates, MCP integration
- `games104-learning-track` — Global roadmap: course resources, chapter-folder mapping (22 chapters), Games101 cross-reference, shader learning path, progress tracking, chapter summaries

## Learning Dashboard

Open `learning-dashboard.html` in a browser to see:
- Overall progress (chapters, knowledge points, assignments)
- Per-chapter details: knowledge points with basic concepts + Unity best practices
- Unity practice assignments for each chapter
- Games101 cross-references for rendering chapters
- Search, filter by status/section, completion toggles
- Progress persists via browser localStorage

After completing any knowledge point or assignment, check its checkbox in the dashboard. The SKILL.md and `Assets/ChapterXX/README.md` should also be updated with written summaries.

## Unity MCP Quick Reference

- Use Funplay MCP tools for Unity editor state and automation
- `execute_code` refreshes assets and waits for compilation before running
- `request_recompile` is rejected while Unity is in Play Mode
- After `enter_play_mode`, poll `tools/list` until the server responds
- Save only intentionally modified scenes or prefabs, then read back values
