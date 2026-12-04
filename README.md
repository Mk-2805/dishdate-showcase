# DishDate

**An iPhone app that turns the recipes you save from TikTok and Instagram into meals you actually cook.**

People save recipes from social media and never cook them. DishDate lets you save a recipe from anywhere, plan the day you'll cook it, and reminds you the evening before with exactly what to buy.

> **Source code is private.** This repo shows what the app does and how it's built. If you're hiring and want to look at the code, [contact me](https://github.com/Mk-2805) and I'll give you read access.

<p>
  <img src="screenshots/02-recipes.jpg" width="200" alt="Recipes screen with a week strip and photo grid">
  <img src="screenshots/03-recipe.jpg" width="200" alt="Recipe page with servings control, Plan and Cook buttons">
  <img src="screenshots/04-plan.jpg" width="200" alt="Week plan with reminder badges">
  <img src="screenshots/05-shopping.jpg" width="200" alt="Merged shopping list grouped by aisle">
</p>

## At a glance

| | |
|---|---|
| **Platform** | iOS (SwiftUI, SwiftData), with a Share Extension |
| **Backend** | Cloudflare Worker in TypeScript, calling Claude to pull recipes out of captions, web pages and videos |
| **Size** | About 14,600 lines of Swift and TypeScript |
| **Tests** | 181 automated tests: 128 core logic, 12 end-to-end UI flows, 41 backend |
| **AI quality** | 41 test questions run against the cooking helper to check its answers |
| **Status** | Working MVP, running on the iPhone. Not on the App Store yet. |

## What it does

**Save from anywhere.** Share a TikTok, an Instagram post or any recipe website to DishDate. It reads the page's recipe data when there is some, and otherwise asks the AI to pull out the ingredients and steps. It can also listen to a saved cooking video and write the recipe from what's said. Every import ends on a screen you can edit, and if an import fails the link is kept as a bookmark, so nothing is lost.

**Plan and get reminded.** Put recipes on a week or month plan. By default, DishDate reminds you at 18:00 the evening before with what you need to buy. Tapping the reminder opens that day's shopping list.

**One merged shopping list.** "2 onions + 1 onion = 3 onions", grouped by supermarket aisle, scaled to the servings you planned.

**Cook mode.** One step at a time, with the screen kept awake. "Simmer for 10 minutes" becomes a one-tap timer that rings even when the phone is locked.

**Ask about this recipe.** A cooking-only AI helper that knows the recipe, the servings and the step you're on. It politely declines questions that aren't about food.

**Pantry.** Keep track of what's at home. Anything you already have is crossed off the shopping list, and "What can I make?" suggests dishes from your saved recipes first, then new ideas you can save or plan in one tap.

<p>
  <img src="screenshots/06-cook-mode.jpg" width="200" alt="Cook mode step with a running 10-minute timer">
  <img src="screenshots/07-ask.jpg" width="200" alt="Asking the AI helper about a watery sauce">
  <img src="screenshots/08-pantry.jpg" width="200" alt="Pantry tab with Did you cook this? and Ready to cook">
  <img src="screenshots/09-what-can-i-make.jpg" width="200" alt="What can I make? answer with dish cards">
</p>

## Engineering highlights

- **Business logic kept apart from the UI.** Anything that can be tested without a screen (ingredient parsing, merging, unit conversion, reminder timing, pantry matching) lives in a separate Swift package with its own tests.
- **Reminders are recalculated, not edited.** After any change, the app works out which notifications *should* exist and replaces the old ones, so a moved or deleted meal can never leave a stale reminder. It stays within iOS's 64-notification limit and handles UK clock changes.
- **Import falls back step by step:** structured recipe data (free and exact), then AI, then a bookmark. The AI's output is checked against a strict schema before the app trusts it.
- **The Share Extension only saves the link.** Extensions have tight memory and time limits, so the main app does the import next time it opens.
- **Built for the UK:** metric units (imperial is converted on import), Monday-first weeks, 24-hour times.
- **Ready for iCloud sync:** the data model already meets CloudKit's rules.

## Design

I explored three visual directions before building, then restyled every screen in the chosen one: "Fresh Market", with herb green, airy white cards and a photo grid.

| First version | Redesign | Today |
|---|---|---|
| <img src="screenshots/evolution-1-first.jpg" width="200" alt="First version: a plain list"> | <img src="screenshots/evolution-2-redesign.jpg" width="200" alt="Redesign with week strip and grid"> | <img src="screenshots/evolution-3-today.jpg" width="200" alt="Today, with photos"> |

## What's next

- A free monthly limit on AI features, which needs accounts
- "Add to list" on AI dish ideas
- Receipt scanning and use-by dates for the pantry

---

© 2026 Mk-2805. All rights reserved. See [LICENSE](LICENSE).
