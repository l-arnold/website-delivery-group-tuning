# Website Delivery Group Tuning

⚠️ **WORK IN PROGRESS - NOT FUNCTIONAL** ⚠️

Attempted enhancement to `website_sale_delivery_group` to respect website-specific filtering.

## Problem

The OCA `website_sale_delivery_group` module creates accordion-style groupings of delivery methods, but bypasses website filtering by using:
```xml
<t t-set="delivery_group_tuple" t-value="[(g, g.carrier_ids) for g in delivery_groups]"/>
```

This fetches ALL carriers in a group via `g.carrier_ids`, ignoring the filtered `deliveries` variable.

## Attempted Solution

Override the template to use filtered deliveries:
```xml
<t t-set="delivery_group_tuple" t-value="[(g, deliveries.filtered(lambda d: d.group_id == g)) for g in delivery_groups]"/>
```

## Issue

**QWeb does not support lambda functions with closures:**
```
ValueError: forbidden opcode(s) in 'lambda': LOAD_DEREF, STORE_DEREF, LOAD_CLOSURE
```

## Workaround Used

**Uninstalled `website_sale_delivery_group` module** - removed grouping entirely rather than fix.

## Potential Solutions

1. **Python Controller Approach** - Move grouping logic to Python model instead of QWeb template
2. **Simpler Template Logic** - Use loop-based filtering without lambdas
3. **Custom Grouping Module** - Build new grouping system from scratch that respects filtering
4. **CSS-Only Grouping** - Use naming conventions and CSS to visually group without backend logic

## Status

🚧 **Non-Functional** - Archived for future development

Current production uses ungrouped delivery methods with website filtering via `website_delivery_website_filter` module.

## Files

- `__manifest__.py` - Module definition
- `views/templates.xml` - Failed QWeb template override
- `models/` - (empty, would need Python approach)

## Requirements

- Odoo 14.0
- `website_sale_delivery_group` (OCA)
- `website_delivery_website_filter` (companion module)

## Author

Landis Arnold - Nomadic Inc.  
https://nomadic.net

## License

LGPL-3
