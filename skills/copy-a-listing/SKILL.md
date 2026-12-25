---
name: copy-a-listing
description: Make a new Etsy listing from one the seller already has, for a similar product, reusing its facts, photos, options and personalization with new text. Use when a seller wants to duplicate, clone or copy their own listing for a variant or new design.
---

# Copy a listing

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and creating the draft are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

For the seller's own listings only. To "copy" another shop's listing: say no to that, and offer to write an original one from the seller's facts and photos.

## Is a copy right

- Another size or colour of the same item usually belongs in the same listing as an [option](../add-options-and-sizes/SKILL.md).
- A second listing of the very same item competes with the first. Say so and ask why they need it.
- A new design, material or product: a copy saves time.

Ask what is different in the new product. Without that the copy would describe the old one.

## Read the old listing

`etsy_get_listing` once: text, price, category, materials, parcel size, who made it and when. `list_photos` once for the photo addresses. If it has options, `get_listing_variations`; if it has personalization, `get_listing_personalization`.

## Write the new one

1. Go through every fact: size, colour, material, price, delivery time, parcel size. Mark each as "same" or "new". Ask only for the new ones.
2. Write a new title, 13 tags and description with the [writing rules](../../references/writing-rules.md). You write it, so no MakeBox AI allowance is used. Do not start with the same words as the old title.
3. Photos: only those that show the new product truthfully. A photo in another colour or with another design stays out. Say which ones you leave out and what new photos are needed.

## Create the draft

Follow [creating the draft](../../references/create-draft.md). Pass the photo addresses of the chosen photos in `photos`, up to 10; more can be added later.

The draft has no options and no personalization yet. After it exists, add them with [options and sizes](../add-options-and-sizes/SKILL.md) and [personalization](../add-personalization/SKILL.md), each with its own yes. Ask for the stock of the new product; do not carry it over.

Do not use `clone_listing_as_new`: it uses the AI allowance, and photos and options do not reach the new Etsy draft. If the seller asks for it by name, tell them that.

## Answer

A table: what stays, what is new, what is missing. Then the new text. After the draft is made: the link, and what still has to be added. The old listing stays as it is.

Not signed in: ask for the text of the old listing and what is different, and write the new one.
