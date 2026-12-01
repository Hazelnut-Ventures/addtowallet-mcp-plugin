---
name: addtowallet-loyalty-checkin
description: Record loyalty stamps/points, venue check-ins and pass scans for AddToWallet customers, and read their activity history. Use at the point of sale, front desk or event entrance.
---

# Loyalty, check-in and scan

Tools: `atw_loyalty_checkin(customer_id, points, note)`, `atw_loyalty_activity_log(customer_id)`, `atw_checkin_customer(customer_id)`, `atw_get_customer_checkin_logs(customer_id)`, `atw_scan_pass(customer_id)`, `atw_search_customers`.

## Workflow
1. Resolve the customer: `atw_search_customers(group_id, query)` (ask which group if unclear). If several match, show them and ask which one. Never guess.
2. Read the history first with `atw_loyalty_activity_log` so you do not double-award.
3. Record exactly one event per user request:
   - stamp/points: `atw_loyalty_checkin` (include a short `note`, e.g. "Order #1234")
   - arrival: `atw_checkin_customer`
   - ticket/entrance scan: `atw_scan_pass`
4. These actions update the customer's wallet pass and may trigger a wallet notification. Report the new balance/state back.

## Cautions
- Confirm points amounts that look unusual (large or negative).
- There is no undo tool for a recorded check-in; if a mistake is made, tell the user and have them correct it in the dashboard.
