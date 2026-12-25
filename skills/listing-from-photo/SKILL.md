---
name: listing-from-photo
description: Create a complete Etsy listing from a product photo or a few facts, with title, 13 tags, description and category, then save it as a draft after approval. Use when a seller wants to list a new physical item, make a listing, or turn a photo into a listing.
---

# Listing from a photo

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and creating the draft are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Look and collect

From the photo take only what is plainly visible: the item, colour, shape, style. A photo does not prove material, size, capacity, origin, safety or that it is handmade. Take those from the seller. Follow the [writing rules](../../references/writing-rules.md).

Write the full text now, even if facts are missing. Do not put a guess or a placeholder in the text; leave the fact out and list it as missing.

## Keywords

Signed in: one `search_keywords` for the phrase that names the item, then one `check_keywords` with up to 40 candidates. Choose by fit first. Not signed in: choose by meaning and say the tags are not measured. Never write a figure you did not receive.

## Write

- **Title:** the item first, then the facts that set it apart.
- **13 tags:** different phrases of two or more words, each 20 characters or fewer with spaces. The draft tool accepts exactly 13, and every one needs two or more words, also in German, Dutch and Swedish. If honest phrases run out, ask for one more fact.
- **Description:** plain text. First sentence says what it is. Then details, how to order, care, delivery, each only if known.

## Answer

The title, the tags on one line, the description in one block, then the missing facts from [missing-facts-check](../missing-facts-check/SKILL.md). Then show the result in [the window](../../references/window.md) if this app can.

## Save the draft

When the needed facts are here, follow [creating the draft](../../references/create-draft.md).
