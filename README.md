# DishDate

**An iPhone app that turns the recipes you save from TikTok and Instagram into meals you actually cook.**

> **Source code is private.** This repo shows the product: the problem, the decisions behind it and the full [product spec](docs/product-spec.md) I work from. If you're hiring and want to see the code too, [get in touch](https://github.com/Mk-2805) and I'll give you read access.

<p>
  <img src="screenshots/02-recipes.jpg" width="200" alt="Recipes screen with a week strip and photo grid">
  <img src="screenshots/03-recipe.jpg" width="200" alt="Recipe page with servings control, Plan and Cook buttons">
  <img src="screenshots/04-plan.jpg" width="200" alt="Week plan with reminder badges">
  <img src="screenshots/05-shopping.jpg" width="200" alt="Merged shopping list grouped by aisle">
</p>

## The problem

People save recipes on TikTok and Instagram and almost never cook them. The saves sit in each app's own folder, half the recipe is spoken in a video, and when someone does decide to cook, they find out at 6pm that they're missing an ingredient.

The gap isn't finding recipes. It's the step between "I'd like to make that" and having the food in the house.

**Who it's for:** UK home cooks who find recipes on social media. iPhone first; Android and other countries later.

## What success looks like

The one measure that matters is **saved recipes that actually get cooked**. The app already records it: cook mode's Finished button and the "Did you cook this?" card both log a cooked meal, so the number exists as soon as real people use the app.

The targets I designed each step against:

| Step | Target |
| --- | --- |
| Save a recipe from TikTok or Instagram | The same two taps as sharing to a friend |
| Plan it | "Thursday dinner, for four" in a few taps |
| Shop for it | A reminder the evening before, listing exactly what to buy |
| First launch | The idea understood in under 30 seconds, then asked for notifications |

**Not tested with users yet.** The first thing to learn is whether people act on the 18:00 reminder. The whole app depends on that moment.

## What I built, and what I left out

**Built:** saving from websites, TikTok, Instagram and cooking videos; a week and month planner; shopping reminders; one merged shopping list; cook mode with timers; an AI cooking helper; and a pantry that crosses things off the list and suggests what to cook.

**Left out of the first version, on purpose:**

- **Accounts.** Recipes stay on the phone, so there's no sign-up between someone and their first saved recipe. Accounts come with the paid plan.
- **Android and other countries.** One platform and one market (UK units, Monday-first weeks, 24-hour times) until the core loop works.
- **Receipt scanning and use-by dates** for the pantry. Useful, but the pantry has to be trusted before it's made richer.
- **"Add to list" on AI dish ideas.** Save and Plan it shipped first because they cover the main path.

## Key decisions

- **The reminder is the product.** Plans fail at the shop, not at the planning stage. So the reminder arrives the day before at 18:00, early enough to shop on the way home, and opens that meal's shopping list.
- **Ask for notification permission in context.** iOS lets an app ask only once, and a cold ask is often refused, after which reminders never work. The ask comes on the last welcome page, after explaining why, and Skip can't jump past it.
- **AI only when it's needed.** Imports read the recipe data built into the page first (free and exact), then ask the AI, then keep a bookmark. A link is never lost, and most imports cost nothing.
- **Label AI honestly.** Every AI import ends on an editable review screen that says the recipe was read with AI and should be checked. A dark sparkle marks everything AI wrote.
- **Keep the AI helper on cooking only.** It knows the recipe, the servings and the step you're on, follows UK food-safety guidance, never promises a dish is safe for an allergy, and politely declines anything that isn't about food. That keeps cost and risk small.
- **Pantry gets its own tab.** I drew two options: its own tab, or a half of the Shopping tab. Its own tab won because it's easier to find and has room for "Ready to cook". The trade-off is that the link with Shopping is less obvious, so crossed-off items say "In your pantry".
- **"What can I make?" starts with recipes you've already saved.** Those answers are worked out on the phone, so they're free and always accurate. New AI ideas come only if you ask.

## Results so far

- **181 automated tests** on every change: 128 for the logic (ingredients, unit conversion, scaling, shopping totals, reminder times across clock changes, timers), 41 for the server, 12 tap-through tests of the main flows.
- **AI helper quality:** 41 test questions covering recipes, food safety, allergies, off-topic and trick questions. 39 passed on the first run; the other 2 were mistakes in the checker, not the answers.
- **AI cost:** about 1.2p a question, so about 36p a month for someone asking 30 questions. That's the basis for choosing a free limit before a paywall.
- **Launch speed:** building tabs only when first opened took the first frame from about 0.6–1.2 seconds to about 0.4–0.8 seconds in the Simulator.

<p>
  <img src="screenshots/06-cook-mode.jpg" width="200" alt="Cook mode step with a running 10-minute timer">
  <img src="screenshots/07-ask.jpg" width="200" alt="Asking the AI helper about a watery sauce">
  <img src="screenshots/08-pantry.jpg" width="200" alt="Pantry tab with Did you cook this? and Ready to cook">
  <img src="screenshots/09-what-can-i-make.jpg" width="200" alt="What can I make? answer with dish cards">
</p>

## Design

I explored three visual directions before restyling: Kitchen Table (warm, editorial), Fresh Market (clean, herb green, airy cards) and Sunday Kitchen (bold, playful). I chose **Fresh Market** because food apps sell on appetite and calm. I built it as a small design system (colours, spacing and shared parts) so new features match without extra work. Secondary text passes the 4.5:1 contrast standard in light and dark mode.

| First version | Redesign | Today |
|---|---|---|
| <img src="screenshots/evolution-1-first.jpg" width="200" alt="First version: a plain list"> | <img src="screenshots/evolution-2-redesign.jpg" width="200" alt="Redesign with week strip and grid"> | <img src="screenshots/evolution-3-today.jpg" width="200" alt="Today, with photos"> |

## Open questions and what's next

**Before the App Store**

1. Test on a real iPhone: TikTok and Instagram sharing, reminder timing and dark mode can't be fully checked in the Simulator.
2. Privacy policy, final name and icon, and the store listing.
3. Accounts, which unlock the paid plan.

**Decisions still open**

- [ ] How many free AI questions a month before the paywall.
- [ ] Which AI model for free users: the current one for everyone, or a model about 40 times cheaper for the free tier.
- [ ] The price of the paid plan.

## How it's built

- **iPhone app** in SwiftUI and SwiftData, with a Share Extension. About 14,600 lines of Swift and TypeScript.
- **Backend:** a Cloudflare Worker in TypeScript that calls Claude to read captions, web pages and video transcripts. The AI's output is checked against a strict schema before the app trusts it.
- **Logic kept apart from the screens** in its own tested Swift package.
- **Reminders are recalculated, not edited,** so a moved or deleted meal never leaves a stale reminder. They stay within iOS's 64-notification limit and handle UK clock changes.

---

© 2026 Mk-2805. All rights reserved. See [LICENSE](LICENSE).
