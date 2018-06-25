### Inherited use cases of a Chef
A Chef can perform all the following use cases of an anonymous user:
* Search for recipes
* View recipe details such as its reviews and ratings from different customers/chefs/critics
* View profile of other users including their liked recipes, rated recipes, followers and following.
* If the other user is a chef, a list of recipes created by him can also be viewed.

## USE CASE 1: Register as a Chef
### Prerequisite:
User is on the [Home](https://eze-cuisine-angular-client.herokuapp.com) page
### Steps to perform:
1. Click on the Register button on the Nav bar (Top right corner)
2. Enter Username as "charlie"
3. Select Role as "Chef"
4. Enter Password as "charlie"
5. Enter Verify Password as "charlie"
6. Click "Register" button
### Result:
Chef will get registered into the system and will be directed to the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page.

## USE CASE 2: Login as a Chef
### Prerequisite:
User is on the [Home](https://eze-cuisine-angular-client.herokuapp.com) page
### Steps to perform:
1. Click on the Login button on the Nav bar (Top right corner)
2. Enter Username as "charlie"
3. Enter Password as "charlie"
4. Click "Login" button
### Result:
Chef will get logged into the system and will be directed to the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page.

## USE CASE 3: Search for a recipe and get it's details
### Prerequisite:
Chef is on any page where there is a search bar in the top nav tab like [Home](https://eze-cuisine-angular-client.herokuapp.com) page, [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page, etc.
### Steps to perform:
1. Click on the Search bar on the Nav bar and enter "pasta"
2. Click on search icon or press Enter key. You'll be directed to a [page](https://eze-cuisine-angular-client.herokuapp.com/search/pasta) with a list of recipes matching the keyword "pasta".
3. Click on any recipe from the list. Say, you select "Salmon Pasta".
### Result:
The Chef will be directed to Salmon Pasta's [recipe details](https://eze-cuisine-angular-client.herokuapp.com/search/pasta/Salmon-Pasta-1952225) page where he can view it's ingredients, servings, time for preparation. Also, he can view a list of reviews from critics and a list of ratings from other users. They can also navigate to the profile of the corresponding user by clicking on their rating/review.

## USE CASE 4: Like/unlike a recipe
### Prerequisite:
Chef is on the [recipe details](https://eze-cuisine-angular-client.herokuapp.com/search/pasta/Salmon-Pasta-1952225) page of say "Salmon Pasta"
### Step to perform:
Click on the circular heart button present on the bottom right corner of the recipe image to like/unlike the recipe 
### Result:
The particular recipe will be liked/unliked by the Chef which can also be viewed from his [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page.

## USE CASE 5: Give rating for a recipe
### Prerequisite:
Chef is on the [recipe details](https://eze-cuisine-angular-client.herokuapp.com/search/pasta/Salmon-Pasta-1952225) page of say "Salmon Pasta"
### Steps to perform:
1. Below the list of ingredients, there are 5 stars present, Chef can select a rating between 1-5 by accordingly clicking on star 1-5. Say you gave 4 stars.
2. Click on the "Submit" button to submit the rating.
### Result:
"Salmon Pasta" will be rated 4 by the Chef and a success message will be displayed saying "Rating submitted successfully".

## USE CASE 6: Update rating for a recipe
### Prerequisite:
Chef is on the [recipe details](https://eze-cuisine-angular-client.herokuapp.com/search/pasta/Salmon-Pasta-1952225) page of say "Salmon Pasta"
### Steps to perform:
1. Below the list of ingredients, your 4-star rating would already be present. Say you wanna update it to 5-star rating. Click on the 5th star accordingly.
2. Click on the "Update" button to submit the updated rating.
### Result:
"Salmon Pasta" will now be rated 5 by the Chef and a success message will be displayed saying "Rating submitted successfully".

## USE CASE 7: View Liked Recipes and unlike a recipe
### Prerequisite:
Chef is on the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page
### Steps to perform:
1. Click on "Liked Recipes" nav tab. A list of recipes which you have liked will be displayed with an "Unlike" button alongside each to unlike it.
2. Find the recipe you wish to unlike, say "Salmon Pasta". Click on the "Unlike" button corresponding to the recipe "Salmon Pasta"
### Result:
The recipe "Salmon Pasta" will be unliked and will disappear from the "Liked Recipes" nav tab's list of liked recipes.

## USE CASE 8: View Rated Recipes
### Prerequisite:
Chef is on the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page
### Step to perform:
Click on "Rated Recipes" nav tab.
### Result:
A list of recipes you have rated will be displayed with corresponding number of stars alongside each recipe.

## USE CASE 9: View Followers, profile of a follower and follow him back
### Prerequisite:
Chef is on the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page
### Steps to perform:
1. Click on "Followers" nav tab. A list of users who follow you will be displayed.
2. Say "alice" follows you. Click on alice's list item to navigate to his [profile](https://eze-cuisine-angular-client.herokuapp.com/profile/alice) page. You'll be able to see a "Follow" button, recipes alice liked, rated, his followers and following.
3. Click on the "Follow" button to follow alice.
### Result:
You've now started following alice. The "Follow" button will change to "Unfollow" button which can be clicked to unfollow alice.

## USE CASE 10: View Following and unfollow a user
### Prerequisite:
Chef is on the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page
### Steps to perform:
1. Click on "Following" nav tab. A list of users whom you follow will be displayed with an "Unfollow" button alongside each to unfollow them.
2. Find the user you wish to unfollow, say "alice". Click on the "Unfollow" button corresponding to the user alice
### Result:
The user "alice" will be unfollowed and will disappear from the "Following" nav tab's list of following users.

## USE CASE 11: Update own profile
### Prerequisite:
Chef is on the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page
### Steps to perform:
1. Click on "Update Profile" nav tab. A form will appear prefilled with already existing data.
2. Update the details you wish to add/update. Note that username, password and role cannot be updated.
3. Click on "Update button" once done.
### Result:
The profile will be updated successfully saying "Profile updated successfully".

## USE CASE 11: Create a recipe
### Prerequisite:
Chef is on the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page
### Steps to perform:
1. Click on "Your Recipes" nav tab. A list of recipes created by the Chef will be displayed below an "Add a recipe" button.
2. Click on "Add a recipe" button. A form will be displayed in a modal.
3. Fill the fields in the form and click "Add" button.
### Result:
Modal will get closed, your new recipe will be created which can be viewed in the list of recipes created by you in the "Your Recipes" nav tab.

## USE CASE 12: Update a recipe
### Prerequisite:
Chef is on the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page
### Steps to perform:
1. Click on "Your Recipes" nav tab. A list of recipes created by the Chef will be displayed below an "Add a recipe" button.
2. Find the recipe you wish to update and click on the blue pencil button. A form will be displayed in a modal with prefilled details of the recipe you wish to update.
3. Update the fields in the form and click "Update" button.
### Result:
Modal will get closed, your recipe will get updated which can be viewed in the list of recipes created by you in the "Your Recipes" nav tab.

## USE CASE 13: Delete a recipe
### Prerequisite:
Chef is on the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page
### Steps to perform:
1. Click on "Your Recipes" nav tab. A list of recipes created by the Chef will be displayed below an "Add a recipe" button.
2. Find the recipe you wish to delete and click on the red trash button.
### Result:
Your recipe will get deleted and will disappear from the list of recipes created by you in the "Your Recipes" nav tab.