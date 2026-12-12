# 🦃 Thanksgiving Host Command Center (`thanksgiving-planner`)

An interactive Thanksgiving menu builder, guest potluck sign-up board, step-by-step recipe walkthrough, master oven/stovetop schedule, and smart pantry/shopping list tool synced with the family's Thanksgiving Google Sheet.

## 📂 Repository Structure

```text
thanksgiving-planner/
├── index.html                      # Standalone interactive web application (Menu, Potluck, Recipes & Shopping List)
├── data/
│   └── initial_data.js             # Complete dataset extracted from all 7 tabs of the family Google Sheet
├── docs/
│   └── thanksgiving_menu_guide.md  # Full Markdown reference guide, schedule diagram & ingredient tables
├── .gitignore                      # Standard Git ignore rules
└── README.md                       # Project documentation
```

## ✨ Key Features

1. **🍽️ Menu Builder & Typical Dishes (`Tab 1`)**
   - Browse all **25 family mainstay and historical dishes** across **Appetizers, Mains, Sides, Desserts, and Cocktails**.
   - **Live Course Balance Tracker**: Compares active dishes against your spreadsheet's suggested targets (`3 Appetizers`, `2 Mains`, `4 Sides`, `3 Desserts`, `1 Cocktail`).
   - **1/2 Batch vs. Full (1x) Scaling**: One-click batch scaling for *Creamy Mashed Potatoes*, *Cheesy Cauliflower Casserole*, *Classic Pan-Dripping Gravy*, and *Brussels Sprouts w/ Pancetta* that automatically recalculates ingredient quantities.

2. **🤝 Guest Potluck & Sign-Up Board (`Tab 2`)**
   - Household cards for **Us (Hosts)**, **Ken & Josie**, **Ellen & Farrell**, and **Richard & Linda**, plus support for adding new households or custom dishes.
   - Assigning a dish to a guest automatically removes its ingredients from the **Host Shopping List** while preserving its reheating slot on the **Master Schedule**.
   - **1-Click Group Text / Email Summary** to share the menu and potluck list with family.

3. **👩‍🍳 Step-by-Step Recipes & Master Schedule (`Tab 3`)**
   - Checkable preparation phases with timing badges and scaled ingredient sidebars for every recipe (including the *Food Network Classic Roast Turkey & Gravy*, *Love & Lemons Butternut Squash Hummus*, *Zingerman's Muscovado Pecan Pie*, and *Coconut Chocolate Chip Almond Cranberry Cookies*).
   - Prominent **Goffle Farm Turkey Giblet Bag Reminder**.
   - **Master Oven & Stovetop Timeline** coordinating Wednesday night prep through Thursday's `1:00 PM` Appetizers, `3:00 PM` Main Feast, and `6:00 PM` Dessert.

4. **🛒 Pantry Inventory & Smart Shopping List (`Tab 4`)**
   - Effortlessly track **how much of each ingredient you already have** using `Have 0`, `1/2`, `Have All` quick buttons or `-` / `+` numeric steppers and direct quantity inputs.
   - Automatically calculates net amounts to buy (`Required - Already Have`) and groups items by **Store Aisle** or **Dish**.

## 🚀 Getting Started

No build step or server is required:
1. Open [`index.html`](./index.html) directly in any modern web browser.
2. All changes (menu selections, guest assignments, recipe step checkboxes, and pantry inventory amounts) persist automatically in `localStorage`.
3. Click **Reset** in the top-right header at any time to restore the baseline data from your Google Sheet.
