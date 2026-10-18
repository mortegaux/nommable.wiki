# Pantry

The **Pantry** page (**Pantry Management** in the header) tracks what you have on hand, what's expiring, and what's running low. Open it from the sidebar. It also powers the **Suggested from your pantry** band on the Recipes page.

## Adding items

Click **Add Item** to open the **Add New Item** form:

- **Item Name** (required)
- **Quantity** (required) — numbers with decimals work.
- **Unit** (required) — for example `kg`, `lbs`, `pcs`.
- **Category** — pick from **Spices & Seasonings**, **Grains & Pasta**, **Canned Goods**, **Baking**, **Oils & Vinegars**, **Condiments**, **Snacks**, **Beverages**, **Dairy**, **Meat & Seafood**, **Produce**, **Frozen**, or **Other**.
- **Location** — where the item is stored.
- **Expiration Date** (optional)
- **Notes** (optional)

Click **Add Item** to save.

## Editing, quantities, and deleting

Items are grouped by category. Each row shows the name, quantity and unit, location, expiry label, and notes.

- **− / + buttons** — nudge the quantity down or up by 0.5.
- **Pencil** — opens the **Edit** dialog with the same fields as adding, plus a **Mark as low stock** checkbox.
- **Trash** — deletes the item after a confirmation.

Use **Search pantry items...** and the **Filter by Category** pills to find things.

## Locations

Click **Locations** to open **Manage Storage Locations**. Built-in locations are **Pantry**, **Refrigerator**, **Freezer**, **Spice Rack**, **Cabinet**, and **Other**. You can add a new location, rename one, or delete one — deleting a location that still holds items asks where to transfer them.

## Expiry

Items with an expiration date show a label: **Expires today**, **Expires tomorrow**, **Expires in N days**, or **Expired**. Items expiring within the next 7 days get a highlighted row, and an alert card at the top of the page lists how many items are **expiring soon** (the first three by name, plus a count of the rest). Set an expiration date when you add an item — without one, Nommable can't warn you.

## Low stock

There is no numeric low-stock threshold to configure. Instead, you flag items manually:

- Tap the warning-triangle button on an item's row to mark it (tap again to clear it), or
- Check **Mark as low stock** in the item's Edit dialog.

Flagged items get a **LOW STOCK** badge and a red highlight, and an alert card at the top shows how many items are **running low**.

## Scan with AI

**Scan with AI** photographs your shelves and lets AI identify what's there. AI must be configured first (see [AI Setup](https://github.com/mortegaux/nommable/wiki/AI-Setup)).

1. Click **Scan with AI** to open **Scan Pantry with AI**. Read the **AI Vision Cost Notice** — photo scanning uses AI vision models, which cost more than text-only AI features.
2. Under **Where are these photos from?**, pick the location the photos show (for example **Refrigerator**). This helps the AI identify items.
3. Click **Take Photo** or **Choose from Gallery** to add photos. You can add up to 5 photos, in PNG, JPG, or WebP format. Tip from the dialog: take one wide photo per space — a whole shelf, or the fridge with the doors open — not one photo per item.
4. Click **Scan N Photos**. AI lists what it found.
5. Review every item before anything is added. Fix names, quantities, units, categories, locations, expiration dates, and notes. Use **+ Add missing item** for anything the AI missed, and the ✕ on a row to drop a wrong guess.
6. If an item is already in your pantry, check **Already in pantry — add to existing quantity instead of creating a duplicate** to merge it into the existing item rather than creating a duplicate.
7. Click **Add N Items to Pantry**. Nothing is added until you confirm this step.

## Suggested from your pantry

The Recipes page has a **Suggested from your pantry** band showing recipes you can cook with what's on hand. Each suggestion carries a **Uses N of M pantry ingredients** badge. Keeping your pantry up to date makes these suggestions better.

## See also

- [Recipes](https://github.com/mortegaux/nommable/wiki/Recipes)
- [Meal Planning](https://github.com/mortegaux/nommable/wiki/Meal-Planning)
- [Shopping Lists](https://github.com/mortegaux/nommable/wiki/Shopping-Lists)
- [AI Setup](https://github.com/mortegaux/nommable/wiki/AI-Setup)