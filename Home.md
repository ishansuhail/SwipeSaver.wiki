# SwipeSaver Wiki

This wiki has detailed information about our project, how to set it up locally, and more!

## About SwipeSaver


### Current Features:
* A user-friendly website for RPI students to be able to see what the dining halls are serving that day
* The website updates daily with the current menu items 
* Homepage Features:
  * Links to pages for the other dining halls
  * Location feature to see how far away you are from each dining hall
  * Status feature to show whether each dining hall is open and if so for what meal
  * The hours of the dining hall for the day
  * A clock feature to see the current time
* Dining Hall Page Features:
  * The user has the ability to click on each food item and the nutritional information will be displayed. 
  * Clicking on a food item adds it to the Calorie Tracker at the top of the page
  * There is an area to rate each meal station 1-5 stars. 
    * Once a rating is submitted, the average rating for that meal station is displayed.

### Features Being Added:
* Sin-up/Log-in pages to provide rating history and make sure each rating is unique
* Contact page for any feedback to be submitted
* About page to learn about SwipeSaver
* Backend databases for more efficient user experience

### Tech Stack
* **Backend**: Django, Python, sqlite
* **Frontend**: HTML/CSS, JavaScript, AJAX
* **Webscraping**: Beautiful Soup

### How it Works
* SwipeSaver gets the menu items from RPI's food vendor (Sodexo). Currently, we are web scraping the data directly from the website using Beautiful Soup every time the user clicks on a dining hall page. However, we are in the process of implementing a database so we can web scrape once a day (at 12:01 am when the menus change over to the current day) and store the food items instead.


## Local Setup