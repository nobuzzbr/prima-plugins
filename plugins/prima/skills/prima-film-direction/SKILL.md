---
name: prima-film-direction
description: "Steer the camera plan of a PRIMA film through MCP: flyover style, general direction, voice, captions, aspect ratio and each shot's title, narration, length and camera. Use when someone wants to change how a PRIMA film looks, sounds or is paced."
---

# PRIMA film direction

Steer the camera plan PRIMA films a project with. A saved plan wins over the one PRIMA proposes, as long as it fits the project's 3D model; films already made never change.

## Read

1. `get_film_direction` with the project. Note its `version` and `source`:
   - `saved`: someone (or you) saved it; the next film follows it.
   - `proposed_by_latest_film` / `proposed_from_model`: what PRIMA would do; saving any change makes it the project's plan.
   - `none`: no model yet. Start a film first; the plan appears once the documents are read.
2. `list_flyover_styles` for the styles and camera presets.

## Change

Call `update_film_direction` with the `version` you read and only what changes:

- `flyover_style_id`: re-cameras every shot in one of PRIMA's six styles. Apply it first; later shot changes go on top of it.
- `general_direction`: the brief for the whole film, one short paragraph: audience, tone, what to show off. Example: "For the plant's board: calm, confident, ends on the finished tank farm at golden hour."
- `voice`, `captions` (`sidecar` or `burned`), `aspect_ratio` (`16:9`, or `9:16` for phones).
- `shots`: changes by shot `id`:
  - `title`: the on-screen title.
  - `narration`: what the narrator says. Keep it to about **14 characters per second** of the shot (a 6 s shot fits about 84 characters). Write it in the language of the film (Brazilian Portuguese by default).
  - `seconds`: 1 to 30. Keep the film's total close to the proposal's: a plan more than a quarter longer than the film was quoted for is not used.
  - `action_prompt`: what happens on screen, concrete and visual ("the crane lifts the last roof truss into place").
  - `camera_preset_id`: one of the presets; it resets that shot's camera move.
  - `cine_override`: one cinematography line for the video model ("slow low dolly, warm late light"); `""` clears it.

If the answer says the plan was saved since, read it again and re-apply your changes; never overwrite someone else's edit blindly.

## Good direction

- Change little at a time and show the person the plan (titles, seconds, narration) before saving.
- Narration says what is being built and why it matters, never camera jargon ("we fly over" is out).
- Work-step shots follow the work's real order; do not reorder what the documents say.
- To see the result, the person starts a new film (`start_film`), which is quoted again.
