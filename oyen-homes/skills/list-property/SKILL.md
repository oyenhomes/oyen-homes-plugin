---
name: list-property
description: Create, check and submit property listings on Oyen Homes. Use when the user wants to list, advertise or upload a home or commercial property for sale or rent, turn notes, spreadsheets or their own web pages into listings, finish an Oyen Homes draft, edit or reprice a listed home, mark it sold or rented, take it down, or ask about seller plans.
---

# List property on Oyen Homes

1. Call `get_account_status` first. If the user is not connected, ask them to connect Oyen Homes and sign in. Never ask for a password or key in chat.
2. Collect what the user has. For a page on their own website, use `preview_listing_from_url`; other property websites are not theirs to copy from. Never guess an address, size, price, currency or feature: leave it out and say it is missing.
3. Before creating anything, confirm that the user owns the property or is authorized to advertise it, and may use the photos. Only then set `attestAuthorized`.
4. Use `create_listing_drafts` (up to 10 at a time). Drafts are private.
5. For each draft, show what is missing in plain words, then fix it with `update_draft` or `add_draft_photos`. To remove or reorder photos, give `update_draft` the photos to keep, cover first. Photos can be public web links. When they are on the user's phone or computer, give them the link from `create_photo_upload_link`.
6. For the map, use `look_up_address`, show the user the map link, and save the position only after they confirm it. When the match is only an area, let them place the pin from the draft's edit link.
7. Submitting can publish the listing straight away. Show the title, address, price with currency, sale or rent, and photo count, and wait for a clear yes for that listing before `submit_draft`.
8. Give the user the link or review status that comes back. Do not promise a publication date, a sale or a number of enquiries.

## Published homes

- `edit_listing` opens a private draft of a listed home. Change it like any other draft, show the user what is different, and wait for a clear yes before `submit_draft`. If the answer says the home would leave the site for review, tell the user, and set `acceptReview` only if they agree.
- `change_listing_price`: read the present price with `get_listing`, show the old and new price with the currency, and wait for a clear yes. The new price is public at once.
- `mark_listing_sold_or_rented`: name the home, say that it leaves the site at once and cannot be brought back here, and wait for a clear yes.
- `take_listing_down` is for a home that was not sold or rented. Same care: it cannot be brought back here.
- `get_listing_activity` shows saves and enquiries. Page views are not available; never estimate them.

Homes with a paid promotion are edited on the Oyen Homes website.

## Plans

When the user asks about plans, limits or ads, use `get_plans` and give the facts and the link. The user pays on the Oyen Homes website. Do not suggest an upgrade the user did not ask about.
