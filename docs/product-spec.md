# DishDate: product spec

*This is the working spec I keep while building DishDate. It is shared as written, open decisions and known issues included. Last updated 3–5 December 2026. Screenshots of the built app are in the [README](../README.md).*

## Overview

DishDate turns the recipes people save on social media into meals they actually cook. It does this by planning them into the week and reminding people what to buy before they cook.

**Who it's for.** UK home cooks who find recipes on TikTok, Instagram and food websites. iPhone first; Android and other countries later.

**The problem.** Saved recipes get lost in each app's own saved folder, so they rarely get cooked. When someone does decide to cook, they often find out at 6pm that they're missing an ingredient.

**The goal.** One place for recipes from anywhere, a plan for the week, and a reminder in time to buy what's needed.

**Status on 3 December 2026.** Every feature in this doc is built and runs in the iPhone Simulator, and the AI server is live. The app hasn't been tested on a real iPhone yet and isn't on the App Store.

**How to read this doc.** Each feature has four parts: the problem, the goal, the solution and the design.

## 1. Recipe library

The library is the home screen: every saved recipe, with what's cooking soon shown first.

### The problem

Recipes live in many places at once: TikTok saves, Instagram collections, browser bookmarks and screenshots. None of them shows which recipes are planned, and none of them scales a recipe or turns it into a shopping list.

### Goal

- Every recipe in one place, whatever its source.
- Find a recipe in seconds, by name or by whether it's planned.
- See at a glance what's coming up this week.

### Solution

- **Three ways in:** import from a link, import from a video, or type it in.
- **Recipe page:** ingredients and method on two tabs, with servings you can change. Amounts scale as you do.
- **Search and filters:** search by name; filter by All, Not planned yet or Imported.
- **This week strip:** the seven days, with a dot on each planned day.
- **Order:** recipes planned soonest come first, with Tonight, Tomorrow or day badges.
- **Actions on the recipe:** Plan, Cook, Ask about this recipe, Edit and Delete. Delete asks for confirmation first.
- **Data stays on the phone.** Recipes are stored on the device, with no account needed.

### Design

- **First version (1 Dec):** a plain list, the same orange icon on every recipe, one long recipe page.
- **Redesign (1 Dec):** week strip, filter chips, a two-column photo grid with day badges, a large picture on the recipe page, and the button pinned to the bottom.
- **Now (3 Dec):** real photos, colour placeholders, and Cook and Ask on the recipe page.

## 2. Saving from websites

Paste or share a recipe link, and DishDate reads the recipe off the page for you to check and save.

### The problem

Recipe websites bury the recipe under adverts, life stories and pop-ups. Copying it out by hand is slow and easy to get wrong, and many use cups and ounces rather than grams.

### Goal

- A website recipe saved in one step, accurate enough to cook from without editing.
- Free and fast for the most common case, with AI only when needed.
- A link is never lost, even when no recipe can be found.

### Solution

The app tries the cheapest, most accurate method first and falls back step by step:

1. **Read the recipe data built into the page.** Most recipe sites include it for Google. It's free, instant and usually exact, and runs on the phone.
2. **Ask the AI** to read the page text if there's no built-in recipe data.
3. **Keep a bookmark** with the page's title and photo if neither works, and say why.

- **Review before saving.** Every import opens a review screen, so mistakes are caught before the recipe is saved.
- **Metric by default.** Imperial amounts are converted to grams and millilitres.
- **Tidy ingredients.** Each line is split into amount, unit and name, so the recipe can be scaled and added to a shopping list.

### Design

The review screen uses the same layout as editing a recipe, so there's one form to learn.

## 3. Saving from TikTok, Instagram and videos

Share a post or video to DishDate, and AI writes out the recipe from the caption or from what's said in the video.

### The problem

This is where most recipes are found today, and the hardest place to keep them. The recipe is often half in the caption and half spoken in the video, with no ingredient list. Each app's own saved folder becomes a long scroll that's never cooked from.

### Goal

- Saving from TikTok or Instagram takes the same two taps as sharing to a friend.
- The recipe arrives as ingredients and steps, ready to plan, not as a link to rewatch.
- People know when AI wrote it, so they check it.

### Solution

- **Share to DishDate.** A share extension appears in the iPhone share sheet. It confirms "Saved to DishDate" and the recipe is processed next time the app opens.
- **Captions.** The DishDate server fetches the post's caption and AI turns it into a recipe.
- **Videos.** For a shared video file, the iPhone turns the speech into text on the device. AI then reads that text together with any caption.
- **Caption plus video.** If a caption has ingredients but no method, the app can listen to the video and combine the two.
- **Never lose a link.** If there's no recipe, the post is kept as a bookmark, and anything said in the video goes into its notes.
- **Honest labels.** The review screen says "We read this with AI, so please double-check the amounts and steps before saving."
- **Fallback for blocked posts.** People can paste the caption themselves when a post can't be read.

### Design

Still to check on a real iPhone: sharing from the TikTok and Instagram apps can't be fully tested in the Simulator.

## 4. Meal planner

Pick a day and a meal for any recipe, and set how many people it's for.

### The problem

Saving a recipe isn't a decision to cook it. Without a plan, saved recipes pile up while the week defaults to the same few meals. Most recipes also serve a different number of people than the household.

### Goal

- Turn "I'd like to make that" into "Thursday dinner, for four" in a few taps.
- Show the week at a glance, and the month for planning further ahead.
- Get amounts right for the people eating, without doing maths.

### Solution

- **Week and month views**, with Today, previous and next.
- **Three meals a day:** breakfast, lunch and dinner. A day can hold more than one meal.
- **Servings per meal.** Ingredient amounts scale to match, on the recipe page, in cook mode and in the shopping list.
- **Plan from either side:** from a recipe (Plan), or from an empty day (Plan a meal, then choose a recipe).
- **Each meal card** shows the recipe photo, the meal, servings and when its reminder will arrive.
- **Remove** a meal with a long press, or from its edit sheet.
- **Shared calendar rules.** Weeks start on Monday, and dates survive clock changes.

### Design

- **First version:** a standard list grouped by day, with coral reminder text.
- **Redesign:** bold day headings with a Today label, a white card per meal, green reminder labels and dashed "Plan a meal" slots for free days. The month view became a calendar card.
- **Now:** a photo on every meal card. A layout bug where photos spilled into the meal name was fixed on 3 December.

## 5. Shopping reminders

A notification before each planned meal says exactly what to buy. This is the feature that makes DishDate different.

### The problem

Plans fail at the shop, not at the planning stage. People remember the recipe but forget an ingredient, or realise on the day that nothing's defrosted or bought. A shopping list only helps if someone remembers to open it.

### Goal

- The right reminder at the right time, without opening the app.
- It lists what's actually needed for that meal, at the right amounts.
- It never nags: one notification per time slot, and none for meals already past.

### Solution

- **Default:** the day before at 18:00, early enough to shop on the way home. It can be changed in Settings, and each meal can have its own timing.
- **Content:** the meal and its ingredients, for example "Tomorrow: Chicken tikka masala. Buy chicken thighs, yoghurt, garam masala and 3 more."
- **Tap to open** the shopping list for that meal.
- **Catch-up at 09:00 on the day** if a meal was planned after its normal reminder time (not for breakfast, when it would be too late).
- **Grouped:** meals with the same reminder time share one notification.
- **Kept up to date:** moving or removing a meal moves or removes its reminder. Times keep to the wall clock when the clocks change.
- **Within iOS limits:** iOS allows 64 waiting notifications per app, so the soonest are kept.
- **Permission asked with context,** on the last welcome page after explaining why.
- **Test reminder** button in Settings to see one straight away.

### Design

Each meal card on the Plan shows its reminder as a green label ("Reminder tomorrow at 18:00").

## 6. Shopping list

One list for any range of days: every planned meal's ingredients, added together and grouped by aisle.

### The problem

Shopping for a week of recipes means reading each one, adding up repeats ("3 onions here, 1 there") and converting units. It's slow and the totals are often wrong, so people over-buy or run short.

### Goal

- A list that's right without any maths, for exactly the meals being shopped for.
- Quick to use in the shop: grouped the way supermarkets are laid out.
- Ticks stay ticked, so it works across several trips.

### Solution

- **Pick the days:** this week, next few days or custom dates.
- **Merged amounts.** The same ingredient from several meals becomes one line. Compatible units are converted (tablespoons and teaspoons become millilitres), while weights and counts stay separate.
- **Sensible rounding.** Whole items round up (you can't buy half an onion); weights don't.
- **Grouped by aisle:** fruit and veg, meat and fish, dairy, cupboard and so on, each showing how many are left.
- **Where it's from:** each line names the meals that need it.
- **Your own items:** add things like kitchen roll.
- **Ticks are remembered** when the date range changes, and ticked items are left out of reminders.
- **Summary:** "28 things left to buy", with a progress bar.

### Design

- **First version:** a plain checklist with amounts inside each item's name.
- **Redesign:** summary card, one date button for the range, aisle headings with "N left", amounts lined up on the right. Unchanged since.

## 7. Fresh Market redesign

On 1 December every screen was restyled in one afternoon, in a look chosen from three directions: B, Fresh Market.

### The problem

The first version worked but looked like a stock iPhone settings screen: plain lists, coral buttons and the same icon on every recipe. Food apps sell on appetite and calm, and it had neither. Every screen was also styled separately, so changes didn't carry across.

### Goal

- A look that feels fresh, calm and about food, and stands out from stock iPhone apps.
- One set of colours, sizes and parts used everywhere, so new features match automatically.
- Readable for everyone, in light and dark mode.

### Solution

Three directions were mocked up on the Recipes and recipe screens:

| Direction | Feel | Decision |
| --- | --- | --- |
| A · Kitchen Table | Warm, editorial, serif type | Not chosen |
| B · Fresh Market | Clean, airy, herb green, white cards | **Chosen** |
| C · Sunday Kitchen | Bold, playful, chunky shapes | Not chosen |

Fresh Market was built as a small design system:

- **Colours:** off-white background (#F5F6F2), white cards, herb green accent (#2E6B45), near-black text (#1C2420), each with a dark-mode version. Secondary text passes the 4.5:1 contrast standard.
- **Shapes and spacing:** shared corner sizes and spacing, so every card and sheet matches.
- **Parts:** filter chips, cards, green primary buttons, white secondary buttons, section titles and recipe summary rows.
- **Rolled out screen by screen:** Recipes, recipe page, Plan, Shopping, Settings, then every sheet and form.
- **Follow-up fix (3 Dec):** the green is now set directly, because iOS sometimes skipped the app-wide colour on the first launch after install and showed blue.

## 8. Recipe placeholders, sample recipes and photos

Recipes without a photo get their own colour and a dish icon, and the three sample recipes now come with real photos.

### The problem

The redesign leaned on photos, but many saved recipes have none (typed in, or links without an image). A grid of identical grey tiles looked broken. New users also opened an empty app with nothing to try.

### Goal

- A library that looks good even with no photos.
- Tell recipes apart at a glance.
- A new user can try planning in their first minute.

### Solution

- **A colour per recipe:** one of five soft colours (sage, tomato, saffron, plum, sky), always the same for the same title.
- **An icon from the title:** a pan for egg dishes, a flame for curries and stews, a fish, a leaf for salads, a cake for bakes, a cup for drinks, otherwise a knife and fork.
- **Try some sample recipes:** bolognese, chicken tikka masala and shakshuka, with photos from Unsplash (free for commercial use, sources recorded).
- **Small and sharp:** photos resized to about 150–300 KB each, about 650 KB in total.
- **Fixed on 3 Dec:** small thumbnails now crop to their frame instead of spilling into the text beside them.

## 9. Fast launch

The app now opens straight into the Recipes screen, with no white flash and a quicker first frame.

### The problem

On opening, the app showed a plain white screen before jumping to its off-white design, which looked like a glitch. It also built all four tabs at once before showing anything.

### Goal

- Opening feels instant and seamless, from the home screen icon to the first screen.

### Solution

- **Launch screen in the app's own background colour,** so the hand-over is invisible.
- **Tabs are built when first opened,** not all at launch. In testing on the Simulator, the first frame went from about 0.6–1.2 seconds to about 0.4–0.8 seconds.
- **App icon recoloured** to the brand green (a placeholder until the name is final).

### Design

There are no new screens: the change is in how quickly and smoothly the existing ones appear.

## 10. Welcome screen

Three short pages, shown once on first launch, explain the idea and ask for permission to send reminders.

### The problem

New users landed on an empty Recipes screen with no idea what made the app different. Reminders, the main feature, need notification permission. iOS lets an app ask only once, and a cold ask with no reason is often declined, after which reminders never work.

### Goal

- Explain the value in under 30 seconds: save it, plan it, get reminded.
- Ask for notification permission at the moment it makes sense, so more people say yes.
- Never get in the way: easy to skip, never shown twice.

### Solution

1. **Save recipes from anywhere:** TikTok, Instagram and websites, drawn as saved recipe cards.
2. **Plan when you'll cook them:** a week strip and a planned dinner, with servings.
3. **Get reminded what to buy:** an example reminder and a ticked shopping list, then **Turn on reminders** or **Not now**.

- **Skip** jumps to the last page, so the permission ask is never skipped silently.
- **Already decided?** If permission was already given or refused, the last button just says Get started.
- **Shown once,** then never again.

### Design

The illustrations are drawn from the app's own parts (cards, week strip, notification), not stock art, so they always match.

## 11. Cook mode

A full-screen, step-by-step view for cooking, with the screen kept on and timers built from the recipe.

### The problem

Cooking from a phone is awkward. The screen locks with messy hands, a long page means scrolling to find your place, and timers live in another app. People also go back and forth checking how much of each ingredient a step needs.

### Goal

- Follow a recipe hands-free from start to finish without losing your place.
- Start a timer for a step in one tap, and hear it even when the phone is locked.
- Have everything out and measured before you start.

### Solution

- **Get everything ready:** a checklist of every ingredient, scaled to the servings, ticked off as you get them out.
- **One step per page:** large text, swipe or tap Next and Back, with progress bars at the top.
- **For this step:** the ingredients the step uses, with amounts, matched from the step's wording.
- **Timers from the text:** "simmer for 10 minutes" becomes a Start 10 min timer button. Ranges use the shorter time, and "1 hour 30 minutes" becomes one timer.
- **Timers keep going:** several can run at once in a tray at the bottom, and each also rings as a notification if the phone is locked.
- **Screen stays on** while cook mode is open.
- **Ask while cooking:** the sparkle button opens the AI helper, which knows the step you're on.
- **Finish page** at the end.

### Design

**Fixed on 3 Dec:** a finished timer's bell animation would have crashed iPhones on iOS 17. It now pulses on iOS 17 and bounces on iOS 18 and later.

## 12. Ask about this recipe (AI cooking helper)

An AI helper for food and cooking questions only, which knows the recipe and the step you're on. Phase 1 is live; it's planned to become a paid feature.

### The problem

Mid-recipe questions come up all the time: "it looks watery", "I've no paprika", "I'm cooking for six". Searching the web means leaving the recipe, wading through adverts and getting answers that don't know your recipe or use US terms. General chatbots don't know the recipe either, and can drift into anything.

### Goal

- Answer the question about this recipe, at these servings, at this step, in a few seconds.
- Be safe: follow UK food safety guidance and never promise a dish is safe for an allergy.
- Stay a cooking tool, not a general chatbot, so the cost and risk stay small.
- Become a reason to pay, once accounts exist.

### Solution

- **Two ways in:** "Ask about this recipe" on the recipe page, and the sparkle button in cook mode.
- **Knows the context:** the recipe, its scaled amounts and, in cook mode, the current step.
- **Suggested questions** built from the recipe, such as "What can I use instead of feta?"
- **Answers stream in** word by word, and can be stopped.
- **Written for UK kitchens:** UK ingredient names, metric amounts, fan-oven temperatures and concrete times.
- **Times become timers** in cook mode ("another 5 minutes" becomes Start 5 min timer).
- **Off-topic questions** get a friendly no straight away, which costs almost nothing.
- **Protected from trick text:** instructions hidden in a saved recipe are ignored.
- **Nothing saved:** the conversation ends when the sheet closes.
- **Model:** Claude Opus 5.5 by Anthropic, through the DishDate server, which holds the key and limits each device to 10 questions a minute.

**Quality.** A set of 41 test questions covers recipe questions, food safety, allergies, off-topic and trick questions. 39 passed on the first run; the other 2 were mistakes in the checker, not the answers.

**Cost.** About 1.2p per question on Opus 5.5 (an estimate from typical question sizes). The test run of 41 questions cost about 50p.

| Use per person | Questions a month | Cost a month |
| --- | --- | --- |
| Light | 10 | about 12p |
| Regular | 30 | about 36p |
| Heavy | 100 | about £1.20 |

**Open decisions**

- [ ] Free limit: how many questions a month before the paywall (needs accounts).
- [ ] Model: Opus for everyone, Haiku 5.5 (about 40 times cheaper) for free users, or a mix.
- [ ] Price of the paid plan.
- [ ] Phase 2: change the recipe ("make it vegan") and save it, and asking by voice.

### Design

- Designed, not built yet: changing the recipe, and the "free limit reached" screen.
- A dark sparkle tile marks everything AI, so it's always clear when an answer comes from AI.

## 13. Pantry

A list of what you've got at home that crosses things off the shopping list and suggests what to cook. Built on 3 December as its own tab (option A).

### The problem

People buy things they already have because the shopping list doesn't know what's in the cupboard. Half-used ingredients go off because nobody remembers them. And "what can I make tonight?" is answered by scrolling, not by looking at what's in the fridge.

### Goal

- Never be told to buy something you already have.
- Keep the pantry accurate without effort, or people stop trusting it.
- Turn what's in the cupboard into a meal, starting with recipes you've already saved.

### Solution

- **Add what you've bought** by typing naturally ("6 eggs, 500g mince, 2 onions"). The app splits it into items, grouped by aisle like the shopping list.
- **Shopping fills the pantry.** Ticking an item on the shopping list adds it, with Undo.
- **The pantry empties the shopping list.** Items a planned meal needs are crossed off with "In your pantry". The pantry is shared out to meals in date order, so a part-covered item shows "Buy 1 (have 2, need 3)". Reminders leave crossed-off items out.
- **Cooking uses it up.** Tapping Finished in cook mode takes that recipe's ingredients out of the pantry. Items that run out are removed, and Undo puts them back. Meals cooked without cook mode get a "Did you cook this?" card on the Pantry tab the next day, which does the same.
- **Always have:** salt, oil and spices have no amount, never run out and are always crossed off.
- **Ready to cook:** saved recipes you can make now, or that are missing one or two things. This is worked out on the phone, so it's free and instant.
- **What can I make?** It starts with your saved recipes: ones you have everything for, otherwise the closest ones, ranked, with "6 of 9 ingredients", a progress bar and what to buy (worked out on the phone, so always accurate). Then "Want some new ideas too?" offers AI ideas from the pantry, using up what goes off first. Filters are Under 30 min, Vegetarian, One pan and Nothing to buy. Answers are one short line and a swipeable row of dish cards. Saved recipes get View and Plan it; new ideas get Save and Plan it, which write the full recipe (about 2p each). It follows the same cooking-only rules as Ask, at about 1p a question, and counts towards the cooking helper's free monthly limit.

**Where it lives: option A chosen**

| | Option A: its own tab | Option B: inside Shopping |
| --- | --- | --- |
| Tabs | Five: Recipes, Plan, Shopping, Pantry, Settings | Four: Shopping has To buy and Pantry |
| Strength | Easy to find; room for Ready to cook | Shows that the two lists feed each other |
| Weakness | A fifth tab; the link to Shopping is less obvious | Pantry is one tap deeper |

**Decided:** Pantry gets its own tab (option A). Cook mode's Finished button updates the pantry, and so does a "Did you cook this?" card for meals cooked without it. Always have staples are in version 1. "What can I make?" counts towards the cooking helper's free monthly limit. Receipt scanning and use-by dates come later.

**Open decisions**

- [x] "Did you cook this?" appears from the day after the meal, for up to three days, then stops asking.
- [x] Items measured differently (a bag against grams) count as covered, marked "check you have enough".
- [ ] Each idea has Save and Plan it (added 3 December). Add to list isn't built.
- [ ] The free monthly allowance needs accounts, like the cooking helper's.

### Design

Crossed-off items keep their place in the list, with a small jar icon and "In your pantry", so you can see why they're not needed.

## 14. Ingredient pictures

Every ingredient now has a small picture next to it: on the recipe page, in the pantry, on the shopping list and in cook mode.

### The problem

Ingredient lists were walls of text. In the shop or at the hob, people scan for one item ("where's the garlic?"), and plain text is slow to scan, especially on a long list.

### Goal

- Spot an ingredient at a glance, in every list.
- Keep the app fast, offline and free: no downloads, no image costs.

### Solution

- **The iPhone's own food emoji** (🧅 🧄 🥚 🍅 🫑 🥕 🧀), each in a small tile tinted by aisle: green for veg, cream for dairy, pink for meat, blue for fish, beige for the cupboard.
- **Picked from the name** with a word list of about 300 ingredient names and 65 pictures. Longer phrases win, so "chopped tomatoes" gets a tin, "black pepper" a salt pot and "chicken stock" a pot rather than a drumstick.
- **Anything without a match** gets its aisle's picture (a spice jar, a tin), so every row has one.
- **Same component everywhere,** so the recipe page, cook mode and the meal editor all got it at once.

Emoji are close rather than exact: red and white onions share 🧅, and beef mince uses 🥩. Real photos would look richer but mean sourcing and licensing hundreds of images.

## 15. Quality, known issues and next steps

181 automated tests check the app on every change, plus 41 test questions for the AI helper.

| Check | Count | What it covers |
| --- | --- | --- |
| Logic tests | 128 | Reading ingredients, unit conversion, scaling, shopping totals, reminder times (including clock changes), timers |
| Server tests | 41 | Request checks, off-topic handling, error messages, rate limits |
| Tap-through tests | 12 | Importing, planning, shopping, reminders, cooking, asking, welcome, pantry |
| AI test questions | 41 | Food safety, allergies, off-topic and trick questions |

**Known issues**

- Fixed on 3 December: deleting a recipe could crash the app (the page tried to redraw the deleted recipe). This was why a tap-through test kept failing on and off.
- Sharing from Safari's tap-through test sometimes fails because of test timing, not an app bug.
- Adding the sample recipes takes about 4 seconds in the Simulator; check on a real iPhone.
- Not yet tested on a real iPhone, so TikTok and Instagram sharing, reminder timing and dark mode need checking there.
- The AI server's key expired once (18 Nov), which broke imports until renewed. The new key's expiry date needs tracking.

**Next, before the App Store**

- [ ] Test on a real iPhone (needs the £79-a-year Apple Developer account).
- [ ] Privacy policy page and Apple's privacy questions.
- [ ] Final name and app icon.
- [ ] App Store listing: screenshots, description, keywords.
- [ ] Accounts (Apple, Google, email) and the paid plan.
- [ ] Android and other countries, after the UK iPhone launch.
