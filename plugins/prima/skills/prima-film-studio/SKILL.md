---
name: prima-film-studio
description: "Make an AI flyover film of a construction work with PRIMA's MCP tools: create the site and project, set its location, upload the plans, start the film, confirm its quote with the person's consent and hand over the film. Use when someone asks for a PRIMA film, flyover or video of a work."
---

# PRIMA film studio

Use the PRIMA MCP tools to take a construction work from its documents to a finished AI flyover film.

## Before anything

1. `get_organisation`: which organisation the connection acts in, its role, credit balance and whether the terms are acknowledged.
2. Talk to the person in their language (PRIMA's own pages are in Brazilian Portuguese). Name things the way PRIMA does: a **site** holds **projects** (works); a project's film runs as a **job**.

## From nothing to a film

1. **Site**: `list_sites`; if the work's site is not there, `create_site`.
2. **Project**: `list_projects` (with `site_id`); else `create_project`.
3. **Location**: `configure_project` with the street address (or latitude and longitude). Optionally set `brand_kit_id` from `list_brand_kits`.
4. **Terms**: if `get_organisation` says they are not acknowledged, call `acknowledge_terms` with `confirmed: false`, show the person the sections, and only after they agree call it with `confirmed: true`.
5. **Documents**: for each PDF (plans, the work's report) or photo:
   - `upload_document` with the file's name, type and exact size in bytes (`wc -c < file`).
   - PUT each part's byte range to its URL, for example:
     ```sh
     tail -c +$((start+1)) plan.pdf | head -c $((end-start)) | curl -sf -X PUT --data-binary @- "$url"
     ```
   - `complete_document_upload`. If it answers `incomplete`, send the `missing` parts it lists and complete again.
6. **Check**: `get_project`; `film.ready` must be true, else `film.needs` says what is missing.
7. **Direction (optional)**: see the *prima-film-direction* skill to set a style or a brief before the film.
8. **Start**: ask the person, then `start_film` with an `idempotency_key` of your own (repeat it if you retry).

## Following a film

Call `get_job` every minute or two, no faster. Reading the documents takes a few minutes; the whole film usually takes well over an hour.

- `waits_for.quote`: the job needs its quote confirmed. Tell the person the **total in credits** and what it covers (`lines`). Only after their explicit yes, and only when the connection acts as an owner, call `confirm_quote`. An editor or viewer connection cannot: tell the person an owner must confirm it on the job page.
- `waits_for.input`: PRIMA needs something only a person can give (an aerial image, the work's steps, a known distance on the plan). Give the person the `page` link; you cannot answer it.
- `status: failed`: say so plainly with the page link; do not start another film without asking.
- `film.ready`: hand over `film.download_url` (valid 15 minutes; call `get_job` again for a fresh one) and the job `page`.

## Rules

- Never spend credits (confirming a quote, ordering a twin, photos) without the person's yes to the amount.
- Never acknowledge the terms on the person's behalf without showing them first.
- If a tool says *Not allowed*, the connection's role is too low: say which role is needed instead of retrying.
