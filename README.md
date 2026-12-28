# Recipe Book

A lightweight, self-contained collection of **Cooking for Engineers–style tabular recipe cards** — built with plain HTML, CSS, and vanilla JavaScript (zero external dependencies, zero build step).

Each recipe card turns prose directions into a left-to-right dataflow table so parallel cooking tracks are easy to scan at a glance, with:

- **Interactive scaling** (`½×`, `1×`, `2×`)
- **Unit toggles** (`Both`, `US`, `Metric`)
- **Click-to-check** mise en place and steps while cooking
- **Light & dark themes** (saved in `localStorage`)
- **Landscape print styling** for physical kitchen cards

## Recipes

- [Gochujang-Glazed Eggplant](recipes/gochujang-glazed-eggplant.html) — adapted from [Serious Eats (Qi Ai)](https://www.seriouseats.com/gochujang-glazed-eggplant-recipe-12203653)

## Repository Layout

```text
.
├── index.html                           # Searchable recipe index
├── recipes/
│   └── gochujang-glazed-eggplant.html   # Standalone tabular recipe card
└── README.md
```

## Hosting on GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Visit `https://blubberyseal.github.io/recipe-book/` once deployment finishes.

You can also open `index.html` directly from your filesystem — no local server required.
