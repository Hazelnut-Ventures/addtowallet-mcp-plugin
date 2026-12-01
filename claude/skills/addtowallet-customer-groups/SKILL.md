---
name: addtowallet-customer-groups
description: Manage AddToWallet customer groups and the customers inside them - create groups, add/update/search/delete customers, check pass delivery status, and retry failed pass generation. Use for audience or member-list management.
---

# Customer groups

Tools: `atw_create_group`, `atw_get_groups`, `atw_get_group`, `atw_update_group`, `atw_delete_group`, `atw_get_group_stats`, `atw_get_group_progress`, `atw_get_customer_system_fields`, `atw_get_group_customer_schema`, `atw_get_customers_by_group`, `atw_search_customers`, `atw_add_customer_to_group`, `atw_update_customer`, `atw_delete_customer`, `atw_bulk_delete_customers`, `atw_get_customer_pass_status`, `atw_retry_failed_passes`, `atw_resend_not_started_passes`, `atw_get_card_by_group`.

## Workflow
- **Understand the schema first**: `atw_get_group_customer_schema(group_id)` and `atw_get_customer_system_fields()` tell you the valid customer fields. Use only those.
- **Add a customer**: `atw_add_customer_to_group(group_id, customer)`, then `atw_get_customer_pass_status` to confirm a pass was issued.
- **Look up**: `atw_search_customers(group_id, query)`; list with `atw_get_customers_by_group(group_id, page, limit)`.
- **Health check**: `atw_get_group_stats` (counts by status) and `atw_get_group_progress` (while generating).
- **Recover**: `atw_retry_failed_passes(group_id)` for failures; `atw_resend_not_started_passes(group_id)` for passes that never started (this notifies people, so confirm the count first).

## Destructive actions
`atw_delete_group` also removes members' passes. `atw_delete_customer` and `atw_bulk_delete_customers` are irreversible. Always list what will be removed (names and count) and get a clear yes before calling them.
