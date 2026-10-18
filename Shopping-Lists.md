# Shopping Lists

Shopping lists keep what you need to buy organized by grocery aisle. Open **Shopping Lists** from the sidebar.

## Creating and managing lists

- Click **Create List** to open **Create Shopping List**. Enter a **List Name** (for example "Weekly Groceries") and click **Create List**.
- Your lists appear under **Your Lists** on the left, each with a progress bar showing how much is checked off. Click a list to open it.
- Rename a list with the pencil icon next to its name; delete a list with the trash icon (you'll be asked to confirm).

## Generating a list from a meal plan

Shopping lists are usually built from a meal plan, not from scratch:

1. Open a meal plan and find the **Shopping List** section.
2. Click **🛒 Check Missing Ingredients**. Nommable compares the plan's recipes against your pantry and lists only what you still need, grouped by recipe.
3. Click **+ Add to Shopping List** to add those ingredients.

See [Meal Planning](https://github.com/mortegaux/nommable/wiki/Meal-Planning) for the full flow.

> The plan flow adds the missing ingredients to a list named **Meal Plan Ingredients**, reusing that list if it already exists (it never asks you to pick a list). After adding, the page navigates to `/shopping-lists/<id>`, but that URL has no matching route, so it lands on the app's **Not Found** page even though the items were added. Open **Shopping Lists** in the sidebar and pick the **Meal Plan Ingredients** list to see them.

## Quick-add

The quick-add bar sits pinned at the top of the open list, so it stays visible while you scroll. To add an item:

1. Type the name into **Add an item…**.
2. Optionally set **Qty** and **Unit**.
3. Check the **Category** — Nommable auto-guesses it from the item name (the field notes "Category (auto-guessed — change it if wrong)"). Pick a different one if the guess is wrong.
4. Click **Add**.

Under the bar, a **Recent:** row shows one-tap chips for items you've used in this list before — tap **+ \<item\>** to add one back instantly.

## Categories (aisles)

Items are grouped under collapsible category headers: **Produce**, **Dairy**, **Meat**, **Seafood**, **Bakery**, **Pantry**, **Frozen**, **Beverages**, **Snacks**, and **Other**. Tap a category header to collapse or expand it.

## Checking off items

- Tap an item's **checkbox** to mark it bought. Checked items move into the collapsed **Completed** section at the bottom.
- Expand **Completed** to see bought items. Uncheck one to move it back to the active list.
- Hover over an item and click the trash icon to delete it.

The list header shows how many items are checked out of the total, and each list in **Your Lists** shows its own progress.

## See also

- [Meal Planning](https://github.com/mortegaux/nommable/wiki/Meal-Planning)
- [Pantry](https://github.com/mortegaux/nommable/wiki/Pantry)
- [Recipes](https://github.com/mortegaux/nommable/wiki/Recipes)