# Importing Recipes

Nommable can pull a recipe in from a website URL, or parse one out of raw pasted text. Both start from the same place: on the Recipes page, open the **Add a new recipe** menu and choose **Import from URL** (hint: "Link, pasted text, or photo"). That opens the **Import Recipes** dialog with three tabs: **Import from URL**, **Paste Text**, and **Image Extract**.

## Import from URL

Best for: recipes on public cooking websites.

1. In the **Import Recipes** dialog, stay on the **Import from URL** tab.
2. Paste the recipe page's URL into **Recipe URL** (it must start with `http://` or `https://`).
3. Click **Import Recipe**.

The recipe is saved immediately and you are taken to its new recipe page — there is no preview step for URL imports, so check the imported recipe and edit anything that looks off. The dialog lists AllRecipes.com, FoodNetwork.com, BonAppetit.com, and SeriousEats.com as examples, plus "many more" — behind the scenes the importer tries the recipe-scrapers library (600+ supported sites), then the page's recipe data, then WordPress and archive fallbacks (below).

### If a site won't import

The importer works through fallbacks automatically:

1. The recipe-scrapers library.
2. The page's structured recipe data (JSON-LD schema), or a manual parse of the page merged with any partial recipe data found there.
3. For WordPress blogs, the public WordPress REST API — this can get through Cloudflare bot protection on WordPress sites (e.g. WP Recipe Maker, Tasty Recipes).
4. An archived copy of the page (Wayback Machine).

If every fallback fails, you get an error. If the site is protected by Cloudflare bot verification and returns a 403, the error says so and suggests copying the ingredients and steps yourself or using the AI recipe extractor (the Paste Text tab or Image Extract tab).

Other things that can block an import: a URL that isn't `http`/`https`, a page with no recognizable recipe content, or a paywalled/login-only page. In those cases, Paste Text below is the usual workaround.

## Paste Text

Best for: recipes from emails, documents, paywalled pages, or any site that won't import by URL. This tab uses AI to parse your text.

1. In the **Import Recipes** dialog, choose the **Paste Text** tab.
2. Paste the raw recipe text into **Recipe Text** — unformatted or poorly formatted text is fine. Include the title, ingredients with quantities, and steps if you have them. The placeholder shows an example layout (title, prep/cook/serves, an Ingredients list, numbered Instructions).
3. Click **Generate Recipe from Text**.
4. Review the preview under **Recipe Extracted Successfully** — title, description, servings, prep/cook times, ingredients, instructions, and tags.
5. Click **Save Recipe** to save it, or **Back** to return to the text and try again. You can edit the recipe after saving.

This tab needs AI configured — if it fails, check your AI setup first (see [AI Setup](https://github.com/mortegaux/nommable/wiki/AI-Setup)). The preview is your chance to catch mis-parsed quantities or missing steps before saving.

## Image Extract (brief)

The third tab, **Image Extract**, extracts a recipe from photos or screenshots (up to 5 files, PNG/JPG/WebP, auto-compressed). It shows an AI vision cost notice — image extraction uses AI vision models, which cost more than text-only AI features — then the same review-and-save preview as Paste Text. Useful for cookbook pages or screenshots from paywalled sites.

## After importing

- Open the imported recipe and check quantities, times, and steps — automatic imports are good but not perfect.
- Edit anything wrong from the recipe page, and add a photo if the import didn't bring one in.
- Imported recipes behave like any other recipe: add them to collections, meal plans, and shopping lists.

## See also

- [Recipes](https://github.com/mortegaux/nommable/wiki/Recipes)
- [AI Setup](https://github.com/mortegaux/nommable/wiki/AI-Setup)
- [Getting Started](https://github.com/mortegaux/nommable/wiki/Getting-Started)