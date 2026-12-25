---
name: printify-listing
description: Write an Etsy title, 13 tags and description for a Printify product and put them back on the product in Printify. Use when a seller works with Printify or print on demand and wants better listing text for a T-shirt, mug, poster or other product.
---

# Text for a Printify product

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and creating the draft are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Connect

`get_printify_status` once. Not connected: the seller connects Printify in MakeBox, Connections. Never ask for a Printify token in the chat. Without a connection write the text from what they paste.

## Choose the product

`list_printify_products` with `source: "printify"` shows one page of 20 products of the Printify shop. Ask which one. `import_printify_products` brings up to 20 into MakeBox as drafts; it only reads Printify. An imported product is in the list without `source`.

Read it once with `get_printify_draft`: the text now, options, `revision`.

## Write

You write the text; it uses no MakeBox AI allowance. `optimize_printify_draft` does use it, so call it only if the seller asks for it and agrees to the cost it shows first.

- Follow the [writing rules](../../references/writing-rules.md). Name the item, the design and who it is for.
- Facts such as fabric, weight, print method and sizes come from the product text in Printify. Do not add "organic", "handmade" or a delivery time by yourself.
- The design must be the seller's own or licensed. A brand, character, team, song text or famous person in it: say that such a listing can be removed, and do not write tags for it.
- Do not write that the seller prints the item themselves. On Etsy they name Printify as production partner.
- 13 tags of two or more words, up to 20 characters each.

## Save

1. Show the title, tags and description next to the text now.
2. After a yes: `update_printify_draft` with the `revision`. This changes only MakeBox.
3. `apply_printify_draft` without `confirm` shows exactly what will change in Printify. Show it and ask again.
4. After that yes: the same call with `confirm: true`, the `preview_key` and the title. It changes title, description and tags in Printify, nothing else. Unclear result: use `refresh_printify_draft`, do not send again.

MakeBox publishes nothing to Etsy here. The seller publishes the product from Printify. If it is already on Etsy, the new text gets there only when they publish it again; tell them to check in Printify which fields are sent.

## Answer

The text ready to copy, then what was saved and where: MakeBox, Printify, or not yet.
