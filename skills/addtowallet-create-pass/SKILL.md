---
name: addtowallet-create-pass
description: Create, preview, edit, share and delete a single Apple Wallet / Google Wallet pass (loyalty card, ticket, coupon, membership) with AddToWallet. Use when the user wants one pass or to change an existing pass.
---

# Create and manage a single pass

Tools: `atw_create_card`, `atw_get_card`, `atw_get_cards`, `atw_search_cards`, `atw_edit_card`, `atw_delete_card`, `atw_get_card_preview`, `atw_get_card_preview_metadata`, `atw_check_sharing_restriction`, `atw_get_share_limit_status`, `atw_get_unused_images`.

## Create
1. Collect from the user: pass type (loyalty, coupon, event ticket, membership, generic), title, description/offer text, brand colours, barcode type and value, and any custom fields.
2. Pass fields are template-specific. Look at an existing pass of the same type (`atw_get_cards` then `atw_get_card`) and copy its field names into `pass_data`. Do not guess keys.
3. Images/logos cannot be uploaded through this server. Ask the user to upload them in the AddToWallet dashboard and give you the resulting URL, or reuse images listed by `atw_get_unused_images`.
4. Call `atw_create_card(pass_data=..., template_id=...)`.
5. Verify with `atw_get_card` and `atw_get_card_preview`, and return the share/preview link to the user.

## Edit
`atw_get_card` first, show the diff, then `atw_edit_card(card_id, fields)` with only the changed fields. Edits propagate to passes already saved in wallets.

## Find
`atw_search_cards(text)` for a name/keyword, or `atw_get_cards(page, limit, status)` to list.

## Share
Before telling the user a pass can be shared, check `atw_check_sharing_restriction(card_id)` and `atw_get_share_limit_status()`.

## Delete
Irreversible. Confirm the card title and id with the user, then `atw_delete_card`. For several, `atw_delete_cards_bulk` after listing every title back to the user.
