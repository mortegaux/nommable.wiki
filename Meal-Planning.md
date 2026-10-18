# Meal Planning

Meal plans assign recipes to days and meals. Open **Meal Plans** from the sidebar. A plan also feeds **Kitchen Today**, tonight's dinner, and shopping lists.

## Creating a plan by hand

Click **Create Meal Plan**. Under **Meal Plan Details**, fill in:

- **Plan Name** (required) — for example "Weekly Meal Plan".
- **Description** (optional) — notes about the plan.
- **Start Date** — defaults to today. The plan covers 7 days starting from this date.

Under **Days**, each day has an **Add recipe** button. Clicking it opens **Add recipe — \<date\>** with a **Search recipes...** box. Pick a recipe to add it to that day.

Each added meal has:

- A **meal type** dropdown: **Breakfast**, **Lunch**, **Dinner**, or **Snack**. New entries default to **Dinner**.
- An optional **time** field. Enter a time if you want the meal scheduled at a specific hour (for example, dinner at 6:30 PM). Meals with a time sort first within the day, in chronological order.
- A **servings** count.
- **Notes (optional)** — free text, such as "serve with garlic bread".
- An ✕ to remove the meal.

You can add as many recipes per day as you like — a main, sides, or dessert. Click **Create Meal Plan** when done. The button stays disabled until the plan has a name and at least one meal.

## Viewing a plan

Open a plan from the Meal Plans list to see its name, description, date range, **Total Prep Time**, **Total Cook Time**, a **Nutrition Overview**, and the **Weekly Schedule** — meals grouped by day with meal-type labels and times. From here you can **Save as Template**, **Export to calendar**, and build a shopping list (below).

## Smart Generate (AI)

Click **Smart Generate** on the Meal Plans page to open the **Intelligent Meal Plan Generator**. AI must be configured first (see [AI Setup](https://github.com/mortegaux/nommable/wiki/AI-Setup)).

1. Under **Select Days**, pick which of the next 14 days to plan.
2. For each day, pick the meal types to generate (**Breakfast**, **Lunch**, **Dinner**, **Snack**).
3. Optionally set **Dietary requirements**, **Cuisine preferences**, and ingredients to exclude.
4. **Avoid recipes used in last N days** defaults to 14 — AI skips recipes you cooked recently.
5. Click **Generate Plan (N meals)** to get a preview.
6. In the preview, review every meal. Use **Replace** on a single meal to get a new AI suggestion for it, or **Replace All Breakfasts** / **Lunches** / **Dinners** / **Snacks** to regenerate a whole meal type. You can also swap in a recipe yourself from the recipe browser.
7. Click **✓ Create Meal Plan** to save the preview as a plan.

## Templates

Templates let you reuse a plan's structure and recipes.

- **Use a template** — on the Meal Plans page, click **Templates** to open **Meal Plan Templates**. Click **Apply** on a template, then enter a **Start Date** and **Plan Name** and click **Create Meal Plan**. Click the trash icon to delete a template.
- **Save a plan as a template** — open a plan and click **Save as Template**. Enter a **Template Name** (required), an optional **Description (Optional)**, and optional **Tags (Optional)** (comma-separated), then click **Save Template**. The template preserves the plan's structure and recipes.

## Shopping list from a plan

On a plan's page, under **Shopping List**, click **🛒 Check Missing Ingredients**. Nommable compares the plan's recipes against your pantry and lists the ingredients you still need, grouped by recipe. Click **+ Add to Shopping List** to add them. If everything is already in your pantry, you'll see **✓ You have all ingredients in your pantry!**

> What happens: the ingredients go into a shopping list named **Meal Plan Ingredients** — Nommable reuses that list if it already exists (it does not create a new list each time, and never asks you to pick a different list). After adding, the page navigates to `/shopping-lists/<id>`, but that URL has no matching route, so it lands on the app's **Not Found** page even though the items were added successfully. Go back to **Shopping Lists** in the sidebar and open the **Meal Plan Ingredients** list to see them.

## Kitchen Today

**Kitchen Today** is the home screen (it opens by default when you sign in). It pulls together what needs attention today:

- **Next up** — the single most useful next action, with a **Take action** button.
- **Tonight's plan** — today's planned meals. If nothing is planned today, it shows the next planned meal instead, with a **Plan a meal** link.
- **Expiring soon** — pantry items expiring within the next 7 days.
- **Prep due** — batch-cooking prep tasks due.
- **Active leftovers** — batch-cooked leftovers that are still good, with their use-by dates.
- **Low stock** — items flagged low stock, plus a footer showing how many items are left on your active shopping lists.
- **Coming up** — the next planned meal after today.

Kitchen Today is read-only — changes happen on the pantry, meal plan, and batch cooking pages.

## See also

- [Shopping Lists](https://github.com/mortegaux/nommable/wiki/Shopping-Lists)
- [Recipes](https://github.com/mortegaux/nommable/wiki/Recipes)
- [Pantry](https://github.com/mortegaux/nommable/wiki/Pantry)
- [Batch Cooking](https://github.com/mortegaux/nommable/wiki/Batch-Cooking)
- [AI Setup](https://github.com/mortegaux/nommable/wiki/AI-Setup)