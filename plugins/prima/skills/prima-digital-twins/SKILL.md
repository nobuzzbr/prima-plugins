---
name: prima-digital-twins
description: "Publish a PRIMA project as an interactive digital twin or flyover page through MCP, share it with private links and take high-quality photos of it. Use when someone asks for a digital twin, a 3D page or a share link of a PRIMA project."
---

# PRIMA digital twins

Turn a delivered film into an interactive page and share it.

## Kinds

- **Flyover page** (`kind: "flyover"`): published at once from the film's scene.
- **Digital twin** (`kind: "twin"`, the default): a detailed, realistic scene of the site. When it has not been built yet, `generate_digital_twin` **orders** it: its price is held from the credits and the twin is published when the build finishes.

An active twin (one with a share link) is billed while it stays active, as the plan says.

## Steps

1. `get_project`: the project needs a delivered job (a finished film).
2. Tell the person what a twin costs and that it is billed while active; with their yes, `generate_digital_twin`.
3. `status: "ordered"`: the build runs for a while; check `list_twins` later.
4. `status: "published"` or `"upgraded"`: share it.

## Sharing

- `create_share_link` makes a private link anyone holding it can open. Options, where the plan includes them: `password`, `expires_in_days`, `watermark`, `embed`. Tell the person who will see it before making one; the first link activates the twin.
- `list_twins` shows each twin's active links; `revoke_share_link` stops one.

## Photos

`take_twin_photo` renders a high-quality still of an active detailed twin (GPU time, charged in credits): a camera `position` and `target` in the twin's site coordinates (metres, y up), a field of view, and a model state. Get coordinates from the person (the twin viewer shows them) rather than guessing. `list_twin_photos` shows when each is ready.
