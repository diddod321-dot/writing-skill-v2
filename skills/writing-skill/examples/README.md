# Examples Index

Load an example when you are about to write in that mode and want to see the format filled in. Examples show **format and level of detail**. Write fresh content for the user's scene; do not reuse these characters, rooms, or actions unless the user asks for them.

| File | Load when... |
|---|---|
| `examples/screenplay-example.md` | Writing Mode A (screenplay): a complete 3-beat scene with dossiers, room lock, 6-field beats, and state deltas. |
| `examples/image-prompt-example.md` | Writing Mode B (image prompts): a complete 3-beat still-image sequence with locked blocks, plus the borderless-strip header used when the user asks for panels in one image. |
| `examples/video-flow-example.md` | Writing Mode C (video / Google Flow): a Start Frame still prompt and a Frames-to-Video clip prompt. |
| `examples/scene-handoff-example.md` | Continuing a scene: the ending handoff of the screenplay example and the next scene that starts from it. |
| `examples/baseline-snippets.md` | You need the original skill's short sample phrasings: mid-action turn, close-detail cause, sightline and scale phrasing, and the weaker-vs-better prompt phrasing table. |
| `examples/baseline-handling-examples.md` | You need adaptable handling skeletons from the extension. Rewrite them for the scene; never copy them verbatim. |

All examples follow the defaults in `DECISIONS.md`: third-person screenplay by default, one landscape frame per beat for separate image prompts; a requested panel strip uses the exact count in one borderless left-to-right row, `50mm–85mm` lens, unedited naked-eye look, and no opening line before the content.
