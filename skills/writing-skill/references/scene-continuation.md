# Scene Continuation & Flow Continuity

Every output must use lifelike, raw, unedited naked-eye reality as defined at the top of [SKILL.md](../SKILL.md).

Use [the Scene Handoff template](../templates/scene-handoff.md). These rules apply to all three modes.

## 1. Writing the handoff

- Build it from the final beat's state delta plus every earlier delta. The scene's state delta covers one beat; the handoff covers the whole ending state.
- Record positions relative to fixed room landmarks as well as screen zones, so the state survives a camera change.
- Left and right always mean the character's own left and right.
- If a value was never established, lock a plausible value and mark it `(assumed)`, as for any dossier. Do not invent a clock reading and present it as given.
- Keep the **Locked Dossiers** and **Locked Room** lines word for word across continuations. Put changes to current appearance and current object positions in the other lines.
- Carry persistent earlier changes forward under **Earlier Changes Still In Effect**. Do not repeat changes that have since been fully undone.
- Keep the last action visibly in progress. Do not reset characters to a neutral stance just to end a scene.

## 2. Continuing a scene

1. Use the pasted Scene Handoff. If the user only says "continue", use the latest Scene Handoff in the current conversation. If none exists, use the final state of the latest scene in this conversation. If there is no previous scene at all, ask the user to paste the Scene Handoff.
2. Re-lock the dossiers and room from the handoff. Copy its locked lines into the new scene. Do not choose new ages, heights, clothes, or room details.
3. Keep the previous mode unless the user names a different one. When the user names a different mode, switch to it and keep the state unchanged.
4. The first new beat starts exactly where **Last Action in Progress** stopped. Do not recap or repeat the previous action. In Mode A, keep the normal screenplay layout (title, fixed sub-heading line, `FADE IN:`, scene heading, locked room and dossiers) and continue the beat numbering from the previous scene.
5. Keep continuous time. The first new beat's time delta is the time since the previous scene ended. For a video clip, the clip's own timestamps restart at `0:00`, while the clock and total elapsed time keep running.
6. Never reset or contradict the handoff. Change a recorded fact only when the user gives a new explicit instruction. If the user explicitly asks for a new location, time jump, camera angle, or outfit, show that change as a clear transition or action, and keep every other recorded fact.
7. If a user supplies the actual last frame or describes it and it differs from the written handoff, use the actual frame for the visible state that the user confirms, record the correction, and keep the handoff for anything off-screen. Without a confirmed correction, the written handoff wins.
8. End the new scene or clip with a new, updated Scene Handoff.

## 3. Google Flow and similar video tools

With every Mode C clip, and with Mode B sequences intended for image tools such as Nano Banana, output a short **Flow Continuity Setup** block **before** the copyable prompt, separate from it. Keep the generation prompt itself affirmative. Include only the setup that applies to the user's tool, plus a short text-only fallback when no fallback is otherwise present.

Google Flow names checked against Google's help pages [Create videos in Google Flow](https://support.google.com/flow/answer/16353334?hl=en) and [Edit videos & build scenes in Google Flow](https://support.google.com/flow/answer/16935718?hl=en). Availability depends on country, model, and subscription.

1. **Same character references:** Reuse the same saved character reference images in every clip. In Flow, use **Video → Ingredients**, or type `@` followed by a saved character's or asset's name. Use 2–3 references in total. Save them at the first clip and record their names in the handoff.
2. **Start from the previous ending:** Pause the previous clip on its final frame and use **Save frame**. Then use **Video → Frames → + Add start frame** (Frames to Video) for the next clip. Alternatively, open the previous clip and choose **Extend** (Google's docs list this for Google AI Plus, Pro, and Ultra subscribers on Omni Flash 1.2); Extend accepts up to 3 image references. Do not use both for the same clip.
3. **Choosing between Frames and Ingredients:** For a continuation with a usable ending frame, use Frames so the clip starts in the exact pose. If the selected Flow model also accepts ingredients with that start frame, add the same character references; otherwise check the ending frame against the original character references first. If appearance has drifted in the ending frame, regenerate a corrected start frame as a still from the original character references. Use Ingredients when no previous ending frame exists.
4. **Repeat locked text:** Every clip's prompt contains the same compact **Locked Continuity** line: characters with scale, current clothing and hair; room and fixed props; lighting. Copy it word for word from the previous clip. Change its wording only when a scripted action changed that fact, and then keep the new wording for following clips. The remaining action lines describe motion.
5. **Same aspect ratio and camera:** Set the same **Aspect ratio** in Flow's video preferences for every clip. Keep the same camera position, lens, height, direction, and 180-degree side unless the user explicitly asks for a change.
6. **One change per clip:** Plan one main change for each clip and name it in the setup block. Supporting body motion and the natural consequences of that change are part of it. Put every requested camera change in its own clip.
7. **Short clips:** Keep clips to 4–8 seconds, matching the duration options the tool offers under **Generation length**. Split longer actions into several clips, each with its own handoff.
8. **Assembly:** When assembling Flow clips, use **Scenebuilder** to arrange them in sequence. When the user requests a smoother join, specify trimming the repeated boundary frame; never require that trim otherwise.

### Fallbacks

| Missing feature | Write this fallback |
|---|---|
| No reference images or Ingredients | Paste the full locked character, room, and lighting text into every prompt, word for word. |
| No start frame and no Extend | Begin the action section with the exact starting pose, facing, hands, and last action from the Scene Handoff, then continue that action. |
| No start frame, but reference images exist | Use the same reference images and add the exact starting state in text. |
| Still-image tool with reference images | Reuse the same character reference images and the previous final image as a reference. |
| Still-image tool without reference images | Repeat the locked text and starting state. |
| No voice or other tool feature | Keep sound and dialogue as text in the prompt. |

## 4. Image sequences across a handoff

When continuing an image sequence, repeat the previous locked camera, room, and character blocks word for word where their facts remain true. If props moved during the previous scene, update only the moved prop positions once at the start of the new sequence, then repeat that updated block through the new sequence. The handoff's current positions decide the new starting state.
