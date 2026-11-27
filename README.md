# May's Recipes

An article-style recipe and baking website built with Vue 3 and Vue Router. Browse featured recipes on the homepage, open a recipe to read its steps, and tick off steps and ingredients as you cook while a progress bar tracks how far along you are.

## Features

- **Homepage** with a list of featured recipe cards, each linking to its own recipe page
- **Recipe view** showing the title, description and numbered steps
- **Progress tracking**: tick steps as done and the progress bar updates automatically
- **Ingredient checklist** to mark off ingredients you already have
- **Article view** showing the title, summary and article body
- **Routing** with Vue Router (no page reloads when navigating)

## Tech Stack

- [Vue 3](https://vuejs.org/) (Composition API, `<script setup>`)
- [Vue Router 4](https://router.vuejs.org/)
- [Vite](https://vitejs.dev/)
- Plain CSS (CSS Grid, custom properties)

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- npm (comes with Node.js)

### Installation

```bash
# install dependencies
npm install

# start the development server
npm run dev
```

Then open the local URL printed in the terminal (usually `http://localhost:5173`).

### Other scripts

```bash
npm run build     # create a production build in /dist
npm run preview   # preview the production build locally
```

## Project Structure

```
src/
├── assets/
│   └── base.css                # global styles and colour variables
│   └── styles.css              # main styles
├── components/
│   └── RecipeList.vue          # list of recipes (RouterLinks)
│   └── SiteNav.vue             # main navigation (RouterLinks)
├── router/
│   └── index.js                # route definitions
├── stores/
│   └── recipeStore.js          # allows for editing and saving recipes
├── views/
│   ├── HomePage.vue            # featured recipes list
│   └── RecipeView.vue          # single recipe with steps and progress bar
│   └── ArticleView.vue         # single article with summary and body
│   └── RecipeOverview.vue      # all recipes with search and filter function
│   └── ManageRecipeView.vue    # single recipe with steps and progress bar
│   └── ArticleOverview.vue     # all articles with filter
│   └── CategoryView.vue        # all categories for filtered views
│   └── NotFoundView.vue        # no recipes or articles found, return to homepage
│   └── Account.vue             # under construction
│   └── About.vue               # under construction
│   └── Newsletter.vue          # under construction
├── App.vue                     # page layout: header, nav, sidebar, content, footer
└── main.js                     # app entry point, installs the router
```

## Routes

| Path            | Name            | View              | Description                                                        |
| --------------- | --------------- | ----------------- | ------------------------------------------------------------------ |
| `/`             | `home`          | `Homepage`        | Featured recipes and latest articles                               |
| `/recipes`      | `recipes`       | `RecipeOverview`  | All recipes with search and category filter                        |
| `/recipe/:id`   | `recipe-detail` | `RecipeView`      | A single recipe, selected by `id`                                  |
| `/manage`       | `manage`        | `ManageRecipeView`| Add, edit and delete recipes                                       |
| `/articles`     | `articles`      | `ArticleOverview` | All articles with category filter                                  |
| `/article/:id`  | `article-detail`| `ArticleView`     | A single article, selected by `id`                                 |
| `/category/:name` | `category`    | `CategoryView`    | Recipes (Baking, Cooking) or articles (other categories) by category |
| `/about`        | `about`         | `About`           | About the site                                                     |
| `/newsletter`   | `newsletter`    | `Newsletter`      | Newsletter page                                                    |
| `/account`      | `account`       | `Account`         | Account page                                                       |

### Route parameters

- `:id` is the numeric id of the recipe or article. It is read in the view with `useRoute()` and converted with `Number(route.params.id)`.
- `:name` is the category name (for example `Baking` or `Healthy Eating`). It must match a name in `src/data/categories.js`.

## How It Works

1. `HomePage.vue` renders a card for each recipe using `v-for`. Each card is a `RouterLink` pointing to `/recipe/<id>`.
2. `src/router/index.js` matches that URL to `RecipeView`.
3. `src/App.vue` renders the matched view inside `<RouterView />`, while the header, sidebar and footer stay in place.
4. `RecipeView.vue` keeps its steps and ingredients in reactive state. A `computed` property works out the percentage of completed steps, which drives the width of the progress bar.

## Design

The colour palette is defined as CSS custom properties in `main.css`:

| Variable       | Colour    |
| -------------- | --------- |
| `--brown`      | `#5c200f` |
| `--orange`     | `#edad4e` |
| `--cream`      | `#faedcb` |
| `--yellow`     | `#f9df70` |
| `--red-orange` | `#d1613c` |
| `--grey`       | `#d9d9d9` |

## Testing

| # | Feature | Test steps | Expected result | Pass/Fail |
| - | ------- | ---------- | --------------- |-----------|
| 1 | Homepage | Open `/` | Up to 3 featured recipes and 3 latest articles are shown | Pass      |
| 2 | Recipe link | Click a recipe card on the homepage | Opens `/recipe/:id` showing that recipe | Pass      |
| 3 | Article link | Click an article on the homepage | Opens `/article/:id` showing title, author, date, summary and body | Pass      |
| 4 | Recipe search | On `/recipes`, type part of a recipe name | List shows only matching recipes, and the count updates | Pass      |
| 5 | Category filter | On `/recipes` or `/articles`, choose a category | Only items in that category are shown | Pass      |
| 6 | Clear filters | Click "Clear filters" after searching | All items are shown again | Pass      |
| 7 | Sidebar category (recipes) | Click **Baking** in the sidebar | Shows recipes in the Baking category | Pass      |
| 8 | Sidebar category (articles) | Click **Healthy Eating** in the sidebar | Shows articles in that category | Pass      |
| 9 | Empty category | Click a category with no items | Shows a "none in this category yet" message | Pass      |
| 10 | Progress tracking | Tick steps on a recipe page | Progress bar and percentage update | Pass      |
| 11 | Add recipe | Submit the form on `/manage` with valid data | New recipe appears on `/recipes` | Pass      |
| 12 | Delete recipe | Delete a recipe on `/manage` | Recipe is removed from all lists | Pass      |
| 13 | Invalid recipe id | Open `/recipe/999` | Shows "no longer available" message, no crash | Pass      |
| 14 | Invalid category | Open `/category/Nonsense` | Shows "Category not found" | Pass      |

## Known Limitations / Planned Work

- Recipe data is currently hardcoded in the views. Every recipe page shows the same placeholder recipe regardless of `id`.
- Move recipe data into a shared file or store so `RecipeView` can look up the right recipe with `recipes.find(...)`.
- Add pages for creating, editing and deleting recipes (e.g. a `/manage` route).
- Wire up the search box, sidebar categories, newsletter and account links, which are currently placeholders.
- Add a not-found route for unknown URLs.

## Author

Amany Rozuan K00331923