---
name: add-personalization
description: "Set up personalization fields on an Etsy listing: a name to engrave, a choice list or a photo upload, with clear instructions and an optional extra price. Use when a seller sells custom or personalized items."
---

# Personalization fields

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and creating the draft are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## What Etsy allows

Up to five fields for a listing:

| Type | For | Limits |
|---|---|---|
| `text_input` | a name, a date, a short text | up to 1024 characters |
| `dropdown` | a font, a thread colour | up to 30 choices, 20 characters each |
| `unlabeled_upload`, `labeled_upload` | a photo or logo from the buyer | labels up to 45 characters |

An extra price is possible only on a text field that is **not** required. It is one fixed amount, not a price per letter.

Something that changes the item itself, such as size, belongs to [options](../add-options-and-sizes/SKILL.md).

## Write the fields

One detail for each field. A short title: "Name to engrave". Then an instruction that prevents mistakes: how many letters fit, where it goes, an example, whether capitals stay as typed. Take the limits from the seller. Required only if you cannot make the item without it.

Do not ask buyers for private data that the item does not need.

## Change

1. `get_listing_personalization` once. Setting the fields replaces the whole set, so carry over those that stay.
2. Show all fields in order: title, type, required or not, limit, instruction, extra price. Name fields that would go.
3. Say that buyers see it at once on an active listing and ask for a clear yes to the full set.
4. `set_listing_personalization` once with `confirm: true`. Then read it back once and report what the read shows.

An empty list removes personalization. Ask for a separate yes.

## Answer

The fields as a buyer will read them. Add one sentence for the description that tells buyers what to write; it is a suggestion and not saved here.

Not signed in: give the fields to type in the Etsy editor.
