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


## Code Information / Local Setup
### 1.) Cloning the Repository
* Under the Code Tab, click the green dropdown that says "Code"
* Copy the cloning link, paste it in your browser, and a clone of the repo should be downloaded
  * Make sure to put your local version of the repo in a folder where you won't lose it
* Once you have the local repo, you can open it in your code editor of choice (VS Code is recommended)

### 2.) Setting up the Code
* In VS Code, Install the GitHub Repositories extension
  * Optional extensions: GitLens & GitHub Pull Requests
* Make sure you are logged into your GitHub account in VS Code
* Now, open the folder your local repo is in in VS Code
* Test if your GitHub account is connected by running the command "git pull origin main"
  * This should respond with a message saying your code is up to date

### 3.) Running the Code
* For first time setup:
  * `python -m venv venv`  (venv is gonna be the name of the virtual environment)
  * `source venv/bin/activate`
  * `pip install django`
  * Then do cd commands to the manage.py directory
  * `python manage.py runserver`
  * If needed: `python manage.py migrate` then run previous command again
  * Control + Click the localhost link in terminal
  * Use control C to exit 

* After first time setup:
  * **`python manage.py runserver`** (or python3)

### 4.) GitHub Commands
* To commit your code to your branch using the terminal, use the following commands:
  * **`git add .`** - This adds all of your changes to staging for committing
  * **`git commit -m " "`** - This commits your code. Fill in the " " with your commit message
  * **`git push`** - This pushes your code to your branch
* To load the newest code changes to your local repo:
  * **`git pull origin name_of_branch`** - This pulls the code from the specified branch to your local repo
* To see which branch you're on:
  * **`git branch`**
* To switch to a different branch:
  * **`git checkout branch_name`**

### Database Admin Login
* **Username**: SSAdmin
* **Password**: helloswipesaver
* **Access**: localhost:8000/admin/
