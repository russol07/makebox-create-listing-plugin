---
name: missing-facts-check
description: Check which facts an Etsy listing still needs before it can be saved as a draft, and ask only for those. Use when a seller asks what is missing, what Etsy requires, why a draft could not be created, or gives a listing that lacks price, size or shipping details.
---

# What is still missing

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and creating the draft are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Ask only for what nobody but the seller can answer. Ask once, in one short list, with the unit you expect. Never fill in a number for them.

| Fact | When it is needed |
|---|---|
| Price | always |
| Packed length, width and height, with the unit | every physical item; MakeBox needs all three |
| Packed weight, with the unit | when the delivery profile uses calculated postage |
| Who makes it, when it was made | when the shop's own listings do not agree |
| Files the buyer gets | digital item, before publishing |
| At least one photo | before publishing |

Do not ask for quantity, delivery profile or category first. MakeBox fills them from the seller's own shop and returns them under `filled_from_shop`. Show those values with the draft so the seller can correct them.

Packed size is the parcel, not the item. Say so, because sellers mix them up.

Material, item size, care and safety are not required, but buyers look for them. Name the two or three that matter most for this item, and mark them as optional.

If a tool refused, repeat its reason in plain words and ask for exactly that fact.

## Answer

First what is needed now, then what is optional, then one line on what is already fine. Then show the result in [the window](../../references/window.md) if this app can.
