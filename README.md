# Odin Recipes

This project from The Odin Project is a three-recipe cookbook and an exercise in linking static web pages. Choose lasagna, quiche or stromboli from the home page. Each recipe has a photograph, an ingredient list you can scan before cooking, and numbered steps to follow in order. [Browse the recipes](https://mikelit15.github.io/odin-recipes/)

![Lasagna recipe with its photograph, ingredients, and six preparation steps.](docs/screenshots/lasagna.png)

## Follow a recipe

Choose **Lasagna** to see the dish pictured above. Its six steps take you from making the sauce through assembling, baking and resting the lasagna. Select **Home** above the photo to return to the index and pick another dish. [Lasagna recipe](recipes/lasagna.html)

The home page and recipes are ordinary HTML files. Each recipe links to the same CSS file, so a stylesheet change applies across the collection. Photographs load from the repository's images folder. To add a dish, copy a recipe page, replace its photo and lists, and add the new link to the home page. [Recipe pages](recipes) · [Stylesheet](styles.css) · [Photos](images)

## What is in the cookbook

| Dish | Ingredients and directions you'll find |
| --- | --- |
| Lasagna | Noodles, meat, cheeses and sauce ingredients. The assembly and resting steps are separate from preparing the filling. |
| Quiche | A pie shell with vegetables, eggs, milk and cheese. The directions have you sauté the vegetables, add the egg mixture and finish baking until the center sets. |
| Stromboli | Pizza dough with meat, peppers, onion and mozzarella. Four short steps cover preheating, cooking the beef, rolling the dough and baking. |

These are brief recipe outlines. Some entries name a group of ingredients or say to preheat the oven without specifying quantities or a temperature. For someone learning HTML, the contrast between the unordered ingredient list and the ordered cooking instructions is visible directly on each page. [Quiche](recipes/quiche.html) · [Stromboli](recipes/stromboli.html)

A single CSS rule centers the photos. The ingredients and directions share a blue border, and the stromboli photo has its own size rule. Following a recipe link loads a different HTML file, so no JavaScript, database or server session is involved.

## Read the quiche directions beside the ingredient list

From the index choose **Quiche** and scroll below the photograph. “Cheeses” appears once in the ingredient list. The directions split its use across two stages. Step 2 adds feta and half a cup of cheddar to the vegetables. Step 4 adds the remaining cheese after the first 15 minutes of baking. The final instruction gives a visual cue to look for in the center. The page gives no oven temperature.

![The quiche recipe’s ingredient list and five numbered steps, including when to add the remaining cheese.](docs/screenshots/quiche-directions.png)

To trace the navigation in the source, open `recipes/quiche.html`. Its **Home** link points one folder up to `../index.html`. In the browser, that link returns to the menu for Lasagna, Quiche and Stromboli.

## Open locally

Download the repository and open [index.html](index.html) in a browser. Keep the folders together so the relative links continue to work.
