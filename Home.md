Welcome to the obodin wiki!

# Working backwards from the user

1. As a user, I'd like to get daily notifications for when my food is about to expire, up to 1 week into the future.
2. As a user, I'd like to get a recommendation from the app for what I should prepare today (based on a list of recipes I normally make), so that my food would not go bad. Should maximize the amount of things that you can use and are about to go bad. If some ingredients are unavailable, present the recipe with that note.
3. As a user, I'd like to set a list of dishes/meals to eat that week, and the app gives a recommendation of which groceries are needed and which are already in the fridge.

# Features
## 0. Landing page in the app 

Requires a Login page. All user stories will be separate pages / modules once the user has logged in.

## 1. As a user, I'd like to get daily notifications for when my food is about to expire, up to 1 week into the future.

When the user is logged in, a page shows up, displaying the current status of the Fridge items - a list of items that are about to expire, and a list of others available (below). Other user stories show up as separate views / panels in the app.

This feature requires a Fridge inventory, including Additions and Removals from the Fridge. Above the lists, a use should have a simple way to choose to add or remove items from the fridge. Possible ways to change the state of the Fridge:

**Additions to the Fridge**

1. scan bar-codes when shopping / putting things into the Fridge
2. auto-parse from bill 
3. manual add

**Removals from the Fridge**

1. manual
2. auto - expired
3. auto - deduct using recipe

# Tech solution

- Requires a datastore and business logic to calculate the display page 
1. Datastore - Cloud database
2. Business logic - Cloud compute
- Backend language: 
1. Kotlin - choose framework
- Frontend language: 
1. JS - choose framework





