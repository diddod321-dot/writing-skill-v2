This repository tells an AI how to write realistic screenplays, image prompts, and video prompts that stay consistent from one scene to the next.  
Start here: [SKILL.md](SKILL.md)  
No skill support? Paste [COMPACT.md](COMPACT.md)

# writing-skill-v2

A clean, portable rebuild of `writing-skill` for photorealistic, physically grounded third-person screenplays, scene panels, and image/video prompts (including Google Flow / Nano Banana / Veo).

## Extension

The writing-skill extension is merged into this same skill. It is not a separate skill, and it always applies together with `SKILL.md`. Extra detail lives in `references/`, `templates/`, and `examples/`.

## What changed from v1

- **Agent Skills format:** `skills/writing-skill/SKILL.md` has valid frontmatter, a specific trigger description, and a body of about 2,400 words.
- **Modular files:** Detailed tables, biomechanics, camera and state-delta rules, Flow workflows, and craft term banks live in `skills/writing-skill/references/` and load only when needed.
- **Filled examples:** `skills/writing-skill/examples/` has a complete 3-beat screenplay, a 3-beat image-prompt sequence, a Start Frame plus Flow video prompt, and the original skill's short sample phrasings.
- **Original screenplay template kept:** `templates/screenplay-beat.md` keeps the original title, sub-heading line, `FADE IN:`, dossier list, and state-delta list.
- **Contradictions resolved:** Each conflicting v1 rule has one default, listed in [`DECISIONS.md`](DECISIONS.md).
- **Self-contained:** References to missing external files and unrelated adapters were removed.
- **Original preserved:** `diddod321-dot/writing-skill` was left untouched as the archive.

Every scene, video clip, and image-prompt sequence ends with a **Scene Handoff** block. Paste it into the next request, or say "continue", to start the next scene exactly where the last one ended.

## Repository layout

```text
writing-skill-v2/
├── README.md
├── SKILL.md                                  # Root copy of skills/writing-skill/SKILL.md
├── llms.txt                                  # Index for AI models
├── COMPACT.md                                # Single-file (<1,500 words) paste-in version
├── DECISIONS.md                              # Contradiction resolutions and defaults
├── AGENTS.md / CLAUDE.md / GEMINI.md         # Coding-agent pointers
├── .github/copilot-instructions.md           # GitHub Copilot pointer
└── skills/writing-skill/
    ├── SKILL.md                              # Main Agent Skill entry point
    ├── references/                           # Dossiers & scale, biomechanics, camera & state delta, prompts, term banks, attire & physics, real-world constants
    ├── templates/                            # Fill-in templates for the three modes
    └── examples/                             # Filled examples for the three modes + baseline snippets and handling baselines
```

## How to install and use

### 1. Apps with skill folders (Cursor, Claude Code, Codex, Gemini CLI, and similar)
1. Copy the whole `skills/writing-skill/` folder, including `references/`, `templates/`, and `examples/`, into the app's skills directory (for example `.cursor/skills/writing-skill/` or `~/.claude/skills/writing-skill/`). The folder name must stay `writing-skill`.
2. Invoke `/writing-skill`, or ask for a screenplay, scene panels, or an image/video prompt. The app loads `SKILL.md` and opens the other files when needed.

### 2. Apps with project or knowledge files (ChatGPT Projects or custom GPTs, Claude Projects, Gemini Gems, Grok projects, and similar)
1. Upload `skills/writing-skill/SKILL.md` plus every file in `references/`, `templates/`, and `examples/` to the project's files or knowledge.
2. Add this line to the project's instructions: "For screenplays, scene panels, and image or video prompts, follow SKILL.md from the project files, and open its references, templates, and examples when SKILL.md says to."
3. If the app cannot follow links between files, upload `COMPACT.md` instead.

### 3. Apps with only custom instructions (or a single instructions box)
1. Paste the full contents of [`COMPACT.md`](COMPACT.md) into the custom instructions, system prompt, or project instructions box.
2. `COMPACT.md` contains the workflow, all three mode templates, defaults, a short example, and the checklist, so it works without any other file.
3. Optionally attach a reference or example file in a chat when you need the full measurement tables or a full example.

### Any app
Start a request with the mode you want, for example "screenplay", "image prompts", or "Flow video prompt". If you don't say, the skill writes a screenplay.
