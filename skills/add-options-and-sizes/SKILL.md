---
name: add-options-and-sizes
description: Set up options such as size, colour or style on an Etsy listing, with a price and stock for each combination. Use when a seller wants variations, sizes, colours or different prices in one listing.
---

# Options and sizes

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and creating the draft are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

The listing must exist first, as a draft or live. New listing: create the draft, then add the options.

## Collect

- The kinds of options and their choices. Up to three kinds; Etsy still turns the third one on shop by shop. Up to 70 choices for each.
- The price for each choice, or for each combination if both matter.
- Stock for each combination. Ask; do not put 1 or 999 by yourself.
- Which combinations do not exist.

Count the combinations: choices multiplied. With a price or stock for every combination Etsy takes up to 400. The same limit applies when a combination is switched off. More: suggest two listings.

Colours, sizes and materials come from the seller.

## Read

Existing listing: `get_listing_variations` once. The tools replace the whole set, so keep what is there and add to it.

## Answer

The full table: each combination, price, stock, on or off. Up to 30 rows; for more show the rule, the lowest and highest price, and the exceptions. Say what buyers will see that they did not see before.

## Save

1. After a clear yes to the table: `set_listing_variations` with `publish: false`. Set `affects_price` for a kind that changes the price.
2. `set_listing_offerings` with `publish: false` and **every** combination, each with price and stock. If one is missing or has no price, the send is refused; a missing stock number becomes 1. Switch off a combination with `enabled: false`.
3. Name the listing and its state, and ask whether to send it to Etsy. After the yes: `push_listing_variations` once with `confirm: true`.
4. Only `sync_status: verified` means it is on Etsy. `unconfirmed`: read `get_listing_variations` before anything else, and do not send again by yourself.

If photos were linked to options before, check those links afterwards.

Not signed in: give the table so that the seller can type it in the Etsy editor.
