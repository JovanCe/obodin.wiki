Welcome to the obodin wiki!

# Working backwards from the user

1. As a user, I'd like to get daily notifications for when my food is about to expire, up to 1 week into the future.
2. As a user, I'd like to get a recommendation from the app for what I should prepare today (based on a list of recipes I normally make), so that my food would not go bad. Should maximize the amount of things that you can use and are about to go bad. If some ingredients are unavailable, present the recipe with that note.
3. As a user, I'd like to set a list of dishes/meals to eat that week, and the app gives a recommendation of which groceries are needed and which are already in the fridge.

# Features
0. Requires a landing page in the app 

a) Login page

1. As a user, I'd like to get daily notifications for when my food is about to expire, up to 1 week into the future.
- Requires a Fridge inventory. Possible ways to get to it:

a) Additions to the Fridge

i) scan bar-codes when shopping / putting things into the Fridge
ii) auto-parse from bill 
iii) manual add

b) Removals from the Fridge

i) manual
ii) auto - expired
iii) auto - deduct using recipe


c) Display page (Fridge status)

- Requires a datastore and business logic to calculate display page 

a) Datastore - Cloud database
b) Business logic - Cloud compute
i) Backend language: Kotlin - choose framework
ii) Frontend language: JS - choose framework





