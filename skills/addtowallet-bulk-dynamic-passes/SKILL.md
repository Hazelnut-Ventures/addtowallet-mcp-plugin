---
name: addtowallet-bulk-dynamic-passes
description: Generate many personalised wallet passes from a dynamic template, a list of recipients, or a CSV file with AddToWallet, and track generation progress. Use for bulk issuance, mail-merge style passes, or per-customer passes.
---

# Bulk and dynamic passes

Tools: `atw_create_dynamic_template`, `atw_get_dynamic_templates`, `atw_get_dynamic_template`, `atw_update_dynamic_template`, `atw_add_dynamic_users`, `atw_update_dynamic_users`, `atw_add_dynamic_cards`, `atw_update_dynamic_cards`, `atw_get_dynamic_pass_users`, `atw_get_dynamic_cards`, `atw_get_dynamic_pass_status`, `atw_get_dynamic_batch_status`, `atw_parse_card_csv`, `atw_get_card_by_bulk_id`, `atw_edit_dynamic_card`, `atw_delete_dynamic_card`, `atw_get_dynamic_card_stats`.

## Workflow
1. **Template**: `atw_get_dynamic_templates` to reuse one, otherwise `atw_create_dynamic_template(template_data)`. Mirror the shape of an existing template; the variable fields (name, tier, expiry...) are what make each pass personal.
2. **Recipients**: either
   - `atw_add_dynamic_users(dynamic_pass_id, users)` with a list of recipient records, or
   - `atw_parse_card_csv(file_url)` for a CSV already reachable at a URL (the server cannot receive file uploads from chat).
   Validate a small sample (3-5 rows) first and show it to the user.
3. **Confirm** the total count before submitting a large batch; passes consume plan quota (`atw_get_billing_save_limit`).
4. **Track**: poll `atw_get_dynamic_pass_status(dynamic_pass_id)` and `atw_get_dynamic_batch_status(request_id)` until done. Do not poll more than every few seconds; report counts, not raw payloads.
5. **Fix**: for failed rows use `atw_update_dynamic_users` then `atw_retry_failed_passes` (see `addtowallet-customer-groups`).

## Notes
- Do not put secrets or unnecessary personal data in pass fields; a pass is visible on the holder's lock screen.
- `atw_delete_dynamic_card` is irreversible; confirm first.
