# Creating the draft

1. Local photo or file: ask to upload it, then use one `get_upload_link` per file and pass the `download_url` on. A public https address of the seller's own photo works directly.
2. Show the whole listing: title, 13 tags, description, price, quantity if given, packed size, photos and files. Name what MakeBox will take from the seller's other listings if they did not say it: quantity, who made it, when it was made, delivery profile and category. Say that it will be a draft that buyers cannot see until it is published. Ask for a clear yes.
3. Call `create_listing` once, with `confirm: true` after the yes and without `publish`. Pass `taxonomy_id` only if the seller chose a category or `search_categories` gave a clear match.
4. Report from the result: the draft link, everything under `filled_from_shop`, and anything under `problems`. Then read it once with `etsy_get_listing` using the returned Etsy listing ID. Say it is created only when that worked.
5. If the result is unclear, look for the draft with `list_listings` and `status: "draft"` before anything else. Never create it a second time by yourself.

Publishing is a separate step. It makes the listing visible and Etsy may charge a fee. Do it only when the seller asks for it, has seen every value, and says yes to publishing.
