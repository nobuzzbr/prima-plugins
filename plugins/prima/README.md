# PRIMA plugins for Claude Code

[PRIMA](https://prima.build) turns a construction work's documents into an AI flyover film and a
digital twin. This marketplace holds the `prima` plugin: PRIMA's MCP server and the skills that
guide Claude through it.

## Install

```bash
claude plugin marketplace add nobuzzbr/prima-plugins
claude plugin install prima@prima
```

Then, in Claude Code, run `/mcp`, choose **prima** and **Authenticate**. Your browser opens PRIMA:
sign in, choose the organisation and the role Claude acts with, and allow. Nothing to copy.
Disconnect any time in PRIMA under **Organização › Acesso MCP**.

## What is in it

- The MCP server at `https://prima.build/api/mcp` (HTTP, OAuth sign-in).
- Skills:
- `prima-film-studio`: Make an AI flyover film of a construction work with PRIMA's MCP tools: create the site and project, set its location, upload the plans, start the film, confirm its quote with the person's consent and hand over the film. Use when someone asks for a PRIMA film, flyover or video of a work.
- `prima-film-direction`: Steer the camera plan of a PRIMA film through MCP: flyover style, general direction, voice, captions, aspect ratio and each shot's title, narration, length and camera. Use when someone wants to change how a PRIMA film looks, sounds or is paced.
- `prima-digital-twins`: Publish a PRIMA project as an interactive digital twin or flyover page through MCP, share it with private links and take high-quality photos of it. Use when someone asks for a digital twin, a 3D page or a share link of a PRIMA project.

On claude.ai or Claude Desktop, add the same address as a custom connector instead
(Settings › Connectors › Add custom connector).

This repository is generated from PRIMA's source; changes made here directly are overwritten.
