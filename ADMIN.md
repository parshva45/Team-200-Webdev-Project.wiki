### Inherited use cases of an Admin
An Admin can perform all the following use cases of an anonymous user:
* Search for recipes
* View recipe details such as its reviews and ratings from different customers/chefs/critics
* View profile of other users including their liked recipes, rated recipes, followers and following.
* If the other user is a chef, a list of recipes created by him can also be viewed.

## USE CASE 1: Login as an Admin
### Prerequisite:
User is on the [Home](https://eze-cuisine-angular-client.herokuapp.com) page
### Steps to perform:
1. Click on the Login button on the Nav bar (Top right corner)
2. Enter Username as "admin"
3. Enter Password as "admin"
4. Click "Login" button
### Result:
Admin will get logged into the system and will be directed to the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page.

## USE CASE 2: Search for a recipe and get its details
### Prerequisite:
Admin is on any page where there is a search bar in the top nav tab like [Home](https://eze-cuisine-angular-client.herokuapp.com) page, [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page, etc.
### Steps to perform:
1. Click on the Search bar on the Nav bar and enter "pasta"
2. Click on search icon or press Enter key. You'll be directed to a [page](https://eze-cuisine-angular-client.herokuapp.com/search/pasta) with a list of recipes matching the keyword "pasta".
3. Click on any recipe from the list. Say, you select "Salmon Pasta".
### Result:
The Admin will be directed to Salmon Pasta's [recipe details](https://eze-cuisine-angular-client.herokuapp.com/search/pasta/Salmon-Pasta-1952225) page where he can view it's ingredients, servings, time for preparation. Also, he can view a list of reviews from critics and a list of ratings from other users. They can also navigate to the profile of the corresponding user by clicking on their rating/review.

## USE CASE 3: Update own profile
### Prerequisite:
Admin is on the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page
### Steps to perform:
1. Click on "Update Profile" nav tab. A form will appear prefilled with already existing data.
2. Update the details you wish to add/update. Note that username, password and role cannot be updated.
3. Click on "Update button" once done.
### Result:
The profile will be updated successfully saying "Profile updated successfully".

## USE CASE 4: Open Admin Page
### Prerequisite:
Admin is on the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page
### Step to perform:
Click on the "Admin Page" button present on the nav bar at the top right of the screen.
### Result:
Admin will be navigated to an [Admin](https://eze-cuisine-angular-client.herokuapp.com/admin) page where he can manage users and recipes.

## USE CASE 5: Add a user
### Prerequisite:
Admin is on the [Admin](https://eze-cuisine-angular-client.herokuapp.com/admin) page
### Steps to perform:
1. Click on the "Manage Users" nav tab.
2. Click on the "Add a user" button. A modal will get opened asking for user details.
3. You must fill out at least the username, password and role fields. Say you chose to create a user with username "dan", password "dan" and role "Customer".
4. Click "Add" button to create the user.
### Result:
Modal will get closed, new user will be created and displayed in the "Customer" column of list of users in the "Manage Users" nav tab.

## USE CASE 6: Update a user
### Prerequisite:
Admin is on the [Admin](https://eze-cuisine-angular-client.herokuapp.com/admin) page
### Steps to perform:
1. Click on the "Manage Users" nav tab.
2. Find the user you wish to update and click on the blue pencil button corresponding to that user. A modal will get opened with a prefilled user information.
3. You can update any information other than username and password.

**NOTE:** You should update role with care so that you do not break the system. For eg: If a user's role is a "Critic" and you wish to update its role to "Customer", you must delete all the reviews submitted by him first, and then update the role. Or, if a user's role is a "Chef" and you wish to update its role to "Critic", you must delete all the recipes created by the Chef along with the likes and ratings on it.

4. Click "Update" button to update the user.
### Result:
Modal will get closed, the user will get updated and displayed in the column of list of updated role in the "Manage Users" nav tab.

## USE CASE 7: Delete a user
### Prerequisite:
Admin is on the [Admin](https://eze-cuisine-angular-client.herokuapp.com/admin) page
### Steps to perform:
1. Click on the "Manage Users" nav tab.
2. Find the user you wish to delete and click on the red trash button corresponding to that user.
### Result:
The user will get deleted and will disappear from the list of users in the "Manage Users" nav tab.

## USE CASE 8: Update a recipe
### Prerequisite:
Admin is on the [Admin](https://eze-cuisine-angular-client.herokuapp.com/admin) page
### Steps to perform:
1. Click on the "Manage Recipes" nav tab.
2. Find the recipe you wish to update and click on the blue pencil button corresponding to that recipe. Note that you can update only the recipes created by a Chef, i.e. the recipes under the column "Chef's Special". A modal will get opened with prefilled recipe details.
3. Update the information which you wish to.
4. Click "Update" button to update the Chef's special recipe.
### Result:
Modal will get closed, the recipe will get updated and displayed in the column of list of "Chef's Special" in the "Manage Recipes" nav tab.

## USE CASE 9: Delete a recipe
### Prerequisite:
Admin is on the [Admin](https://eze-cuisine-angular-client.herokuapp.com/admin) page
### Steps to perform:
1. Click on the "Manage Recipes" nav tab.
2. Find the recipe you wish to delete and click on the red trash button corresponding to that user. You can delete recipes of any type, whether Chef's Special or Yummly's special.
### Result:
The recipe will get deleted and will disappear from the list of recipes in the "Manage Recipes" nav tab.