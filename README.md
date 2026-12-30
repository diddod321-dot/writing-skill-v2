# writing-skill-v2

A clean, portable, Agent Skills–compliant rebuild of `writing-skill` for writing photorealistic, physically grounded third-person screenplays, scene panels, and image/video prompts (including Google Flow / Nano Banana / Veo).

## What changed from v1

- **Agent Skills compliant:** `skills/writing-skill/SKILL.md` has valid YAML frontmatter, a specific trigger description, and a concise body under 3,000 words (~5,000 tokens).
- **Modular references:** Detailed tables, biomechanics, camera/state-delta rules, Flow workflows, and deduplicated craft term banks live in `skills/writing-skill/references/` and load only when needed.
- **Contradictions resolved:** Every conflicting rule from v1 (panel layout, camera locks, lens ranges, film-stock look, output modes, scale ratios, prop repetition) has one clear default documented in [`DECISIONS.md`](DECISIONS.md).
- **Self-contained:** Removed broken references to missing external files (`writing-skill.pdf`, `Audit-Skill.pdf`, `writing.gdoc`, `MEMORY.md`) and unrelated adapters.
- **Original preserved:** The original `diddod321-dot/writing-skill` repository was left untouched as the historical archive.

## Repository layout

```text
writing-skill-v2/
├── README.md
├── COMPACT.md                                # Single-file (<1,500 words) paste-in version
├── DECISIONS.md                              # Contradiction resolutions and defaults
├── AGENTS.md / CLAUDE.md / GEMINI.md         # Coding-agent entry pointers
├── .github/copilot-instructions.md           # GitHub Copilot pointer
└── skills/writing-skill/
    ├── SKILL.md                              # Main Agent Skill entry point
    ├── references/
    │   ├── dossiers-and-scale.md             # Dossiers, 1:7.5 ratios, 6"–12" scale & landmark tables
    │   ├── mid-action-and-biomechanics.md    # Causal kinetic chain, gait, friction, adult handling
    │   ├── camera-continuity-and-state-delta.md # Blocking, optics, sightlines, carry-forward ledger
    │   ├── image-and-video-prompts.md        # Still-frame & Google Flow / Nano Banana / Veo guide
    │   └── term-banks.md                     # Deduplicated HAVE / AVOID craft term banks
    └── templates/
        ├── screenplay-beat.md                # Dossier + 6-field beat + state-delta template
        ├── image-prompt-sequence.md          # Locked-block still-frame sequence template
        └── video-flow-prompt.md              # Frames-to-Video / Veo clip template
```

## How to install and use

### Apps that support Agent Skills (Cursor, Claude Code, Codex, Gemini CLI, etc.)
1. Copy or symlink `skills/writing-skill/` into your app's skills directory (for example, `.cursor/skills/writing-skill/` or `~/.claude/skills/writing-skill/`).
2. Invoke `/writing-skill` or ask for a screenplay, scene panels, or story-to-image / video prompt. The app loads `SKILL.md` automatically and reads individual `references/` files on demand.

### Apps without skill-folder support (Grok, ChatGPT, Claude web, Gemini web, etc.)
1. Open [`COMPACT.md`](COMPACT.md).
2. Paste its full contents into the app's **Custom Instructions**, **Project Instructions**, or **System Prompt** box.
3. If you need the 6"–12" measurement tables or term banks in a specific chat, attach `skills/writing-skill/references/dossiers-and-scale.md` or `term-banks.md`.
