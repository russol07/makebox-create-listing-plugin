# Create Listing for Etsy

Turn a product photo and a few facts into a complete Etsy draft. You check every word and number before it is created.

## What you can do

- **Start from a photo.** Claude writes the title, 13 tags and the description from what it can see and what you tell it.
- **Get asked only for what is missing.** Price, packed size and other facts only you know are never guessed.
- **List a digital product.** File formats, sizes and how the buyer gets the files are written clearly.
- **Add options and sizes.** Price and stock for every combination.
- **Add personalization.** A name, a choice or a photo from the buyer.
- **Copy your own listing.** Reuse the facts and photos for a similar product, with new text.
- **Write for Printify.** Title, tags and description for a print on demand product.

## Try it

- "Create an Etsy listing from this photo. Ceramic, 12 oz, I make it myself."
- "What facts are still missing before this can be an Etsy draft?"
- "Make an Etsy listing for my printable planner, 5 PDF files."
- "Add sizes S, M and L to my listing, L costs 4 dollars more."

## The window in the chat

The new listing with its text, tags and the facts that are still missing, which you can type in. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Writing the text changes nothing. After you approve the listing, Claude creates one draft in your Etsy shop and reads it back. Quantity, who made it, when it was made, delivery profile and category come from your other listings unless you give them, and Claude shows you what was filled in. Buyers cannot see a draft. You publish it yourself on Etsy, or ask Claude to and approve that separately. Etsy may charge its listing fee when a listing is published. Options and personalization can also be added to a listing that is already on Etsy, after you approve the full set. Text for a Printify product is saved in Printify, not on Etsy.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/mcp`. That server also has tools this plugin does not use, such as deleting listings, changing shop settings, working with orders and using your MakeBox AI allowance. Claude can use them only if you ask for that work.

## What you need

A photo or a few words are enough for the text. Creating the draft needs a MakeBox account with your Etsy shop connected, and for a physical item the packed length, width and height.

Sign in once: in Claude open Customize, Connectors, MakeBox, Connect. In Claude Code use `/mcp`, choose `makebox`, then Authenticate. MakeBox has a free allowance and paid plans. Your account page shows your plan and limits: https://app.makebox.ai/account

This plugin is part of the MakeBox app and uses the same account as the other MakeBox plugins. Choose this one for new listings. To improve a listing you already have, use SEO Optimize Listing for Etsy. MakeBox for Etsy covers the whole shop, including orders.

## Data

Claude sends MakeBox the request it needs: the listing you approved, its photos or files, and the keywords to look up. MakeBox reads and updates Etsy with the permission you gave when you connected your shop. When it reads or updates a listing from your connected shop, it also keeps a copy in your MakeBox account. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://makebox.ai/privacy) and [terms](https://makebox.ai/terms).

## Good to know

A draft is not a published listing. Search placement, views and sales are not guaranteed.

Help: https://makebox.ai/contact

The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy, Inc.
