Welcome to the obodin wiki!

# Working backwards from the user

1. As a user, I'd like to get daily notifications for when my food is about to expire, up to 1 week into the future.
2. As a user, I'd like to get a recommendation from the app for what I should prepare today (based on a list of recipes I normally make), so that my food would not go bad. Should maximize the amount of things that you can use and are about to go bad. If some ingredients are unavailable, present the recipe with that note.
3. As a user, I'd like to set a list of dishes/meals to eat that week, and the app gives a recommendation of which groceries are needed and which are already in the fridge.

# Features
## 0. Landing page in the app 

Requires a Login page. All user stories will be separate pages / modules once the user has logged in.

## 1. As a user, I'd like to get daily notifications for when my food is about to expire, up to 1 week into the future.

This requires a Fridge inventory, including Additions and Removals from the Fridge. Possible ways to get to it:

### Additions to the Fridge

1. scan bar-codes when shopping / putting things into the Fridge
2. auto-parse from bill 
3. manual add

### Removals from the Fridge

1. manual
2. auto - expired
3. auto - deduct using recipe


c) Display page (Fridge status)


# Tech solution

- Requires a datastore and business logic to calculate display page 




a) Datastore - Cloud database
b) Business logic - Cloud compute
- Backend language: Kotlin - choose framework
- Frontend language: JS - choose framework





