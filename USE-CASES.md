# USE CASE 1 - User follows a user
This use case is a user to user relation where user of any role (customer/chef/critic) can follow user of any other role unless he is logged in into the system.
### Prerequisite:
User is on any page where he can see a list of users for example his own [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page where he can see his followers/following or he is on the [recipe details](https://eze-cuisine-angular-client.herokuapp.com/search/pasta/Salmon-Pasta-1952225) page of Salmon pasta where he can see the list of users who rated or reviewed this recipe. 
### Steps to perform:
1. Say the user see a user "bob" in the list of users. Click on bob's list item to navigate to his [profile](https://eze-cuisine-angular-client.herokuapp.com/profile/bob) page. The logged in user able to see a "Follow" button, recipes "bob" liked, rated, his followers and following.
2. Click on the "Follow" button to follow "bob".
### Result:
The user has now started following "bob". The "Follow" button will change to "Unfollow" button which can be clicked to unfollow "bob". The user can see himself/herself on the list of followers of "bob" (in "bob"'s profile) and also see "bob" on the list of following users on their profile page.

# USE CASE 2 - User searches for a recipe by name, ingredient, cuisine or course
This use case is for any anonymous or logged in user by which they can search for recipes by name such as "Salmon Herb Pasta", ingredient such as "tomato", cuisine such as "Indian" or course such as "Desserts".
### Prerequisite:
Customer is on any page where there is a search bar in the top nav tab like [Home](https://eze-cuisine-angular-client.herokuapp.com) page, [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page, etc.
### Steps to perform:
1. Click on the Search bar on the Nav bar and enter any recipe keyword such as "pasta"
2. Click on search icon or press Enter key. 

### Result:
You'll be directed to a [page](https://eze-cuisine-angular-client.herokuapp.com/search/pasta) with a list of recipes matching the keyword "pasta". This page consists of recipes fetched both from Yummly remote api (in the top) and also the recipes added by users with role "Chef" (below the pagination component) as Chef's Specials.

# USE CASE 3 - User views details of a particular recipe listed in the search results
This use case is for any anonymous or logged in user by which they can view details of a particular recipe.
### Prerequisite:
User is on the page where search results are shown. For example, you typed "pasta" in the search bar and you are on the [page](https://eze-cuisine-angular-client.herokuapp.com/search/pasta) with a list of recipes matching the keyword "pasta".

### Steps to perform:
1. Click on any recipe from the list. Say, you select "Pizza Pasta".

### Result:
The user will be directed to Pizza Pasta's [recipe details](https://eze-cuisine-angular-client.herokuapp.com/search/pasta/Pizza-pasta-333870) page where he can view it's ingredients, servings, time for preparation. Also, he can view a list of reviews from critics and a list of ratings from other users. The user can also navigate to the profile of the corresponding user by clicking on their rating/review.

# USE CASE 4 - Users view recipes related to them
This is a use case for any logged in user (chef, critic or customer but not anonymous user or admin) by which they can view the recipes liked, rated, reviewed (in case of critic only) or created (in case of chef only) by them.

## USE CASE 4.1 - Users can view the recipes liked by them
### Prerequisite:
User is logged in  into the system and is on his/her profile page.
### Steps to perform:
1. When a user lands on his/her own profile page, a list of recipes which they have liked will be displayed with an "Unlike" button alongside each to unlike it. They can manually click the "Liked Recipes" nav tab if any other nav tab is currently selected. 

## USE CASE 4.2 - Users can view the recipes rated/reviewed by them
### Prerequisite:
User is logged in  into the system and is on his/her profile page.
### Steps to perform:
1. Click the "Rated Recipes" nav tab.

### Result:
A list of recipes which the user has rated will be displayed with corresponding number of stars alongside each recipe.
If the logged in user is a "Critic", he can also view his review along with the corresponding number of stars alongside each recipe. The user can click on any recipe to view its details or update rating/review.

## USE CASE 4.3 - Users can view the recipes created by them
### Prerequisite:
User of role "Chef" is logged in into the system and is on his/her profile page.
### Steps to perform:
1. Click the "Your Recipes" nav tab.

### Result:
A list of recipes which the "Chef" has created will be displayed with two buttons to edit/delete alongside each recipe.
There is also a button to add more recipes above this list and the chef can navigate to the details page of any particular recipe by clicking the corresponding row in the list.

# USE CASE 5 - Users view all the users related to them
This is a use case for any logged in user (chef, critic or customer but not anonymous user or admin) by which they can view the list of users followed by them and the list of users that they are following.
### Prerequisite:
User is logged in  into the system and is on his/her profile page.

## USE CASE 5.1 - Users view all their followers 
### Steps to perform:
1. Click the "Followers" nav tab.

### Result:
A list of users that follow the logged in user will be displayed which on clicking navigates to the profile of corresponding user.

## USE CASE 5.2 - Users view all the users that they follow (following users)
### Steps to perform:
1. Click the "Following" nav tab.

### Result:
A list of users that the logged in user is following will be displayed with a button to Unfollow the user alongside each user. The user list item can be clicked to navigate to the profile of corresponding user.

# USE CASE 6: User related to a recipe

## USE CASE 6.1: User likes/unlikes a recipe
Any logged in user (chef, critic or customer but not anonymous user or admin) can like/unlike a recipe
### Prerequisite:
User is on the [recipe details](https://eze-cuisine-angular-client.herokuapp.com/search/pasta/Salmon-Pasta-1952225) page of say "Salmon Pasta"
### Step to perform:
Click on the circular heart button present on the bottom right corner of the recipe image to like/unlike the recipe.
### Result:
The particular recipe will be liked/unliked by the user which can be noticed as number of likes would increase by one/decrease by one and can also be viewed under "Liked Recipes" tab from his [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page.

## USE CASE 6.2: User rates a recipe/updates the rating
Any logged in user (chef, critic or customer but not anonymous user or admin) can rate a recipe.
### Prerequisite:
User is on the [recipe details](https://eze-cuisine-angular-client.herokuapp.com/search/pasta/Salmon-Pasta-1952225) page of say "Salmon Pasta"
### Steps to perform:
1. Below the list of ingredients, there are 5 stars present, Customer can select a rating/update the rating between 1-5 by accordingly clicking on star 1-5. Say you gave 4 stars.
2. Click on the "Submit"/"Update" button to submit/update the rating.
### Result:
"Salmon Pasta" will be rated 4 by the user and a success message will be displayed saying "Rating submitted successfully". The same can also be viewed under "Rated Recipes" tab from his [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page.

## USE CASE 6.3: Critic reviews a recipe/updates the review
Only a critic can review a recipe
### Prerequisite:
Critic is on the [recipe details](https://eze-cuisine-angular-client.herokuapp.com/search/pasta/Salmon-Pasta-1952225) page of say "Salmon Pasta"
### Steps to perform:
1. Below the list of ingredients, there are 5 stars present, Critic can select a rating between 1-5 by accordingly clicking on star 1-5. Say you gave 4 stars.
2. Write some review in the text area below the star rating, say you entered "Very tasty!".
3. Click on the "Submit" button to submit the rating.
### Result:
"Salmon Pasta" will be rated 4 and reviewed as "Very tasty!" by the Critic and a success message will be displayed saying "Rating submitted successfully".

4. Now, below the list of ingredients, your 4-star rating and "Very Tasty!" review would already be present. Say you want to update it to 5-star rating and review as "Very very tasty!!!". Click on the 5th star accordingly and update the text in the text area to "Very very tasty!!!".
5. Click on the "Update" button to submit the updated rating.
### Result:
"Salmon Pasta" will now be rated 5 and reviewed "Very very tasty!!!" by the Critic and a success message will be displayed saying "Rating submitted successfully". The same can also be viewed under "Rated Recipes" tab from his [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page.

## USE CASE 6.4: Chef creates/updates/deletes a recipe
Only a chef can create/update/delete a recipe.
### Prerequisite:
Chef is on the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page
### Steps to perform:
1. Click on "Your Recipes" nav tab. A list of recipes created by the Chef will be displayed below an "Add a recipe" button.
2. Click on "Add a recipe" button. A form will be displayed in a modal.
3. Fill the fields in the form. For eg. enter recipe name as "Super tasty pasta", enter each ingredient in different line say:
* 1pkt pasta
* sauce of 4 tomatoes
* chopped chillies
* chilly flakes
* oregano

image URL as "https://creamcentre.com/files/6513/6057/3678/pasta_in_pasta.jpg", number of servings as 4 and total time required as "2 hr".

4. Click "Add" button.
### Result:
Modal will get closed, recipe "Super tasty pasta" will be created which can be viewed in the list of recipes created by you in the "Your Recipes" nav tab.

5. Click on the blue pencil button corresponding to "Super tasty pasta" recipe you just created. A form will be displayed in a modal with prefilled details of the "Super tasty pasta" recipe.
6. Update the fields in the form you wish to update, say you wish to change the recipe name to "Tasty pasta" and number of servings to 2.
7. Click "Update" button.
### Result:
Modal will get closed, "Tasty pasta" recipe will be set which can be viewed in the list of recipes created by you in the "Your Recipes" nav tab.

8. Click on the red trash button corresponding to the "Tasty pasta" recipe.
### Result:
The recipe "Tasty pasta" will get deleted and will disappear from the list of recipes created by you in the "Your Recipes" nav tab.

# USE CASE 8: Admin creates a user
### Prerequisite:
Admin is registered in the system.
### Steps to perform:
1. Login into the system from [Login](https://eze-cuisine-angular-client.herokuapp.com/login) page using username "admin", password "admin".
2. On the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page, click on the "Admin Page" button.
3. On the [Admin](https://eze-cuisine-angular-client.herokuapp.com/admin) page, click on the "Manage Users" nav tab.
2. Click on the "Add a user" button. A modal will get opened asking for user details.
3. You must fill out at least the username, password and role fields. Say you chose to create a user with username "dan", password "dan" and role "Customer".
4. Click "Add" button to create the user.
### Result:
Modal will get closed, new user will be created and displayed in the "Customer" column of list of users in the "Manage Users" nav tab.

# USE CASE 9: Admin lists all users
### Prerequisite:
Admin is registered in the system.
### Steps to perform:
1. Login into the system from [Login](https://eze-cuisine-angular-client.herokuapp.com/login) page using username "admin", password "admin".
2. On the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page, click on the "Admin Page" button.
3. On the [Admin](https://eze-cuisine-angular-client.herokuapp.com/admin) page, click on the "Manage Users" nav tab.
### Result:
You will be able to see all three types of users (Customer, Critic, Chef) in their respective lists.

# USE CASE 10: Admin edits/updates a user
### Prerequisite:
Admin is registered in the system.
### Steps to perform:
1. Login into the system from [Login](https://eze-cuisine-angular-client.herokuapp.com/login) page using username "admin", password "admin".
2. On the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page, click on the "Admin Page" button.
3. On the [Admin](https://eze-cuisine-angular-client.herokuapp.com/admin) page, click on the "Manage Users" nav tab.
2. Find the user you wish to update and click on the blue pencil button corresponding to that user. Say, you wish to update the user "dan". A modal will get opened with a prefilled user information.
3. You can update any information other than username and password. Say you add his first name as "Dan", last name as "Brown", email as "dan.brown@gmail.com".

*NOTE:* You should update role with care so that you do not break the system. For eg: If a user's role is a "Critic" and you wish to update its role to "Customer", you must delete all the reviews submitted by him first, and then update the role. Or, if a user's role is a "Chef" and you wish to update its role to "Critic", you must delete all the recipes created by the Chef along with the likes and ratings on it.

4. Click "Update" button to update the user.
### Result:
Modal will get closed, the user dan will get updated and displayed in the column of list of "Customer" in the "Manage Users" nav tab.

# USE CASE 11: Admin removes a user
### Prerequisite:
Admin is registered in the system.
### Steps to perform:
1. Login into the system from [Login](https://eze-cuisine-angular-client.herokuapp.com/login) page using username "admin", password "admin".
2. On the [Profile](https://eze-cuisine-angular-client.herokuapp.com/profile) page, click on the "Admin Page" button.
3. On the [Admin](https://eze-cuisine-angular-client.herokuapp.com/admin) page, click on the "Manage Users" nav tab.
4. Find the user you wish to delete, say dan, and click on the red trash button corresponding to dan.
### Result:
The user dan will get deleted and will disappear from the list of users in the "Manage Users" nav tab.