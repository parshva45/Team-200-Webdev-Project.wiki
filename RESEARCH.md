# Following are the three topics we propose:

## 1. Home Away From Home

### Problem Statement:

Many students plan to come abroad (for example, US) for higher studies and one of the biggest challenges faced by such students initially is to find a safe and reasonable place of accommodation before they could dive into the hectic schedule of the semester. It would be good if the students could get access to one single source to look through all such apartment rentals in the city of their university.

On the other side, many people would like to rent their house in order to make some money but find it difficult to spare time for the search of tenants and also for the paperwork involved in completing the whole process. Our web application solves exactly this problem of helping students to get sure of their accommodation probably even before getting into the country and forms a platform for lessors to post their listings.

### Target Audience:

1. The primary target audience would be students planning to come to the US for further studies, but this application is not limited to students but also to any tenant who is looking for accommodation on a temporary basis.

2. The second type of audience would be lessors who are willing to rent their apartments/properties.

3. The third type of audience would be the real estate agents/brokers who form a link between the lessee and the lessor as we discussed that the landlord might not be able to look for tenants on his own.

### Solution Proposal:

Lessees such as students would come to our web application to search for apartments in their desired choice of city/neighborhood. They could search for a city/neighborhood and get all the apartment listings in that city highlighted on a map, they could also view the details such as neighborhood, amenities and contact the real estate agents for further details or viewing appointments. For adding a particular apartment that the user liked to favorites or bookmarking it, the user needs to provide his identity by either logging in or registering.

The lessors could log in to view their listings, edit them or even add a new listing.
The broker could log in to get himself affiliated with one of the listings for which he would request/follow the corresponding lessor and the lessor could accept/reject the application based on the broker fee charged or reviews of that particular broker. The broker could also manage the listings that he is affiliated to like view, edit or add one.

### Data source:

We will use Google Maps API to display the listings in the selected city/neighborhood on it's map to the user. We will also use Zillow API network particularly GetUpdatedPropertyDetails API that returns all of the home facts that have been edited by the home's owner or agent such as:

* Property address
* Zillow property identifier
* Posting details such as the agent name, MLS number, price, and posting type.
* Up to five photos of the property.
* Updated home facts such as beds, baths, square footage, home description, and neighborhood and school names.

## 2. EzeCuisine - A Restaurant Website

### Problem Statement:

We’ll start from the assumption that a restaurant business already serves food in a dine-in way. It is sometimes inconvenient for people to come to the restaurant themselves because of various factors like long distance from their homes/offices, heavy traffic jams on roads while traveling or long waiting periods at the restaurants.

After getting a table, looking at the menu is the first task performed. A worst-case scenario could be looking at the prices and realizing that the prices have hiked beyond your expectations and now, it is difficult and maybe embarrassing as well for you to leave the restaurant, and you end up ordering at least something and wasting money.

For now, let’s assume it’s not that case. Still, ordering food can be frustrating sometimes. There is quite a chance that your order is misheard, misunderstood or misplaced, which can make you lose your time and patience. Also, you need to make sure of the restaurant timings, as most of them aren’t open 24/7.

### Target audience:

1. An ideal target audience for this website would be a restaurant which already serves food in a dine-in way and delivers food to your doorstep but does not have any online presence. Basically, it has set-up a fast order counter and packaging food stop. Also, it is important for the restaurant owner to not only understand why they need an online website but also to acknowledge the opportunities that “doing online right” would represent to their businesses.

2. Another target audience would be the customers who would love to conveniently order food and enjoy their favorite savories without worrying about traveling, traffic, waiting or the service offered by a restaurant.

### Solution proposal:

Nowadays we are more connected than ever. Whatever question one might have, the answer will many times be: “Google it!”. I’ve just googled “where should I eat tonight”. 33 million results. 33 million pages committed to helping me figure this out. No matter how big or small, no matter the industry, every business just needs to have a basic web presence. The point is: start easy, start small.

A website that is clean, appealing and easy to find is needed. Why? Because a clean website reflects professionalism in the kitchen, the appealing images create an appetite and some basics SEO rules guarantee that people can find/discover the restaurant online.

It’s very convenient. Today, more people than ever order online thanks to the smartphones and tablets. Whether stuck in traffic, riding the bus or on a break, anyone can place an order quickly and easily, as opposed to waiting until getting home or starting to call.

We all need to agree that people spend more and more money online. Technology has brought e-commerce in our everyday life and habits, and the younger generations have no barriers to adopting new ways of shopping. The food industry makes no exception.

No misunderstandings and no frustrations anymore. There is a 100% clarity on what the customer ordered and he can rate the service too, which ensures that he gets the best service by the restaurant because a higher average user rating is always desired by the restaurant.

Even though availability of a dish may not be in sync with the actual availability (which in ideal case is appreciated to be in sync), and if the customer’s order is still placed, once the restaurant realizes it, the customer hasn’t lost much of his resources, and making a few more clicks is much better for him than sitting on the restaurant table after waiting for a long time and staying in a dilemma whether to order something else or just leave.

The restaurant may not be open 24/7, but deciding on the delivery hours can acquire more customers than usual. Also, an online menu is simpler to manage and order from, sparing the customer from any chance of embarrassment of leaving the restaurant due to hiked prices. And if the delivery charges are lesser than your traveling expense, the customers would love this easy ordering way using the website as they save money as well.

### Data source:

1. Yummly API: The transport is HTTP. It tries to conform to REST principles. The endpoint for the current API version is http://api.yummly.com/v1. All other URLs are relative to this endpoint. There are currently two API calls: Get Recipe and Search Recipes. The data returned by the API is encoded as JSON.

2. Foodpairing API: This JSON based API allows to compare food experiences including menu, ingredients and beverage descriptions, categorization, nutrition, origin, season, cuisine and more. Foodpairing is a tool used to discover new flavor combinations. API Endpoint is https://api.foodpairing.com. Architectural Style is REST and supported Response Format is JSON.

## 3. Movies Hub:

### Problem statement:

There are very fewer websites which provide a variety of facilities to the users like getting details about any movie or actor, rating and reviewing movies and allowing movie actors to customize their own page.

We all are aware of huge fan bases of every actor all around the world. But, there is no centralized place where a fan can not only view an actor’s past and upcoming movies but also get information directly from actors like most recent pictures, announcements, etc.

Also, there are very few places for actors, crew members, producers, directors to showcase their talent or get themselves connected to their fans.

### Target Audience:

1. This website would be highly beneficial to huge fan bases who like to get updated information of their actors and the movie industry from trustworthy sources.

2. Another type of target audience would be actors, crew, members, producers, directors etc who could sign in to create their own page and edit it. Also, the actors or other celebrities who wish to have their fans regularly acquainted about them and their upcoming movies, put their resume on display and also add personal information about them would love this website.

### Solution proposal:

Users could search for any type of movie information such as movie cast, genre, release date, plot etc. To add one movie to their watchlist or to edit a movie page, the user would have to identify themselves by logging in or registering.

Actors, crew members, producers, directors etc can post their own resume and upload photos of themselves and could also get accessed via their agent contact information.

Giving the actors options to choose what information they would like to share and what they would like to keep as private would satisfy the actors to join this system as their privacy is taken care of. Also, allowing actors to communicate with their fans and make announcements allows them to stay connected with them.

### Data source:

http://www.omdbapi.com - The OMDb API is a RESTful web service to obtain movie information, all content and images on the site are contributed and maintained by other users of this API. 

https://api.themoviedb.org - There are 3 ways to search for and find movies - /search, /discover, /find. API is available for everyone to use. A TMDb user account is required to request an API key.