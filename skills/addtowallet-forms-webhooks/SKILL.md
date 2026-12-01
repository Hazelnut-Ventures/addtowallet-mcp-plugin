---
name: addtowallet-forms-webhooks
description: Create and manage AddToWallet sign-up / lead-gen forms that issue passes, and configure outbound webhooks that notify other systems about pass events. Use for acquisition forms and integration setup.
---

# Forms and webhooks

Tools (forms): `atw_save_form`, `atw_update_form`, `atw_update_form_name`, `atw_get_form`, `atw_get_user_forms`, `atw_delete_form`.
Tools (webhooks): `atw_list_webhooks`, `atw_create_webhook(url, events, extra_fields)`, `atw_update_webhook`, `atw_delete_webhook`, `atw_get_webhook_logs`.

## Forms
1. `atw_get_user_forms` to see what exists; copy the shape of an existing form (`atw_get_form`) for `atw_save_form(form_data)`.
2. Tell the user what data the form will collect so they can add the needed consent/privacy wording.
3. `atw_delete_form` may also remove passes generated from it. Confirm first.

## Webhooks
1. Only register `https://` URLs the user owns or controls. Ask for the endpoint and the events; never invent either.
2. `atw_list_webhooks` to avoid duplicates, then `atw_create_webhook`.
3. After creation, use `atw_get_webhook_logs` to verify deliveries; investigate non-2xx outcomes before declaring success.
4. Do not echo webhook secrets or signing keys back into chat.
