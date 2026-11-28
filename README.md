# Odin Recipes

A small HTML and CSS project from The Odin Project. Choose lasagna, quiche, or stromboli from the home page to see the dish, its ingredients, and an ordered list of cooking steps. [Open the recipe site](https://mikelit15.github.io/odin-recipes/).

![Lasagna page with a photo of a slice above its ingredient list and six preparation steps.](docs/screenshots/lasagna.png)

*The lasagna page. The Home link above the photo takes you back to the three recipes.*

## Open it locally

Download the repository and open [index.html](index.html) in a browser. Keep the folders together so the page can load its stylesheet and images. No installation or build step is required.

Choose **Lasagna**. You should see the photo, an ingredient list starting with meat, and six steps from making the sauce to letting the lasagna rest. Select **Home** to try another dish.

## How the pages fit together

Each dish has its own HTML file in [recipes](recipes). The recipe pages share [styles.css](styles.css) and load their photos from [images](images). To add a dish, copy an existing recipe page, update its photo and lists, then add a link to it in the home page.
