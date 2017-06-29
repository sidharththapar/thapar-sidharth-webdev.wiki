# Testing:

I would highly recommend you to first read the "Prototype" wiki-page.

## Home Page: 
### Header shows-
1. "Press-Portal" Brand Icon which is "HOME" button at all instances,
2. "Search" button takes you to the Search Page,
3. "Login" allows registered user to login.
4. "Register" allows anonymous user to register.  
### Footer shows-
1. "NEWS-API" courtesy button to give us free access to their wonderful API. 

### Top Slider-
shows the 3 main features of the application. (Become a Reader, Publisher and Search anonymously)

### Latest feed in categories of Sports, Business and Technology
retrieves live posts from "News API" and displays in the for of slider. One for each category.

## Register Page 
gives you an option to register as a Reader or a Publisher.

## Login Page
allows registered users to login or use there existing Google/Facebook Ids to login.

## Profile Page
Once you register and login profile welcome page will appear. It includes a left panel and a right panel.
### Left Panel includes the actions that a Reader/Publisher/Admin can take. 
#### For a Resder-
i) My Subscriptions
ii) My Followers
iii) Saved Posts
iv) Readers you follow
v) All Publishers
vi) Edit profile
vii) Unregister
viii) Logout

Results for (i)-(iv) appear on the right panel.
(iii),(v) and (vi) will take you to the home page. 
(i),(ii) and (iv) show you a list as an accordian.

#### For Publisher-
i) All publishers 
ii) My Posts
iii) Add New Post
iv) Edit profile
v) Unregister
vi) Logout
vi) My Subscribers

Results for (i)-(iv) appear on the right panel.
(v),(vi) will take you to the home page. 
(vii) shows you a list of subscribers as an accordian.

## Post Display Page
when you click on "My Posts" and select a post-title, when registered as "Publisher", and 

"Saved Posts" > post-title when registered as a "Reader".

## Publisher Blog Page
opens when you click on "All Publishers" and select a publisher name.

## Search Page 
any user (anonymous/reader/publisher/admin) can navigate to the search page clicking on "SEARCH" tab in the header at all times. Here user can select a broadcaster form the dropdown. Search and see the search result clicking on "Search Results". Selecting a post title to view the details of the post on the right panel.

***

# Testing Steps for most of the use cases is described in the Prototype Wiki Page 
I will be covering Admin use cases in detail. 

## Use Cases for Admin
### 1. An admin creates a user-
* Login with admin/admin 
* Click on "Add New User"
* Enter details and submit. 

### 2. An admin lists all users
* Login with admin/admin 
* Click on Monitor All Users
* Here you can see all the registered users and their details listed(if on desktop).
* Also you can see the new user you just created.

### 3. An admin edits/updates a particular user
* Once you Click on Monitor All Users you can see all the registered users and their details.
* You can click on the "PENCIL" symbol beside the user details.
* the details will appear in the Edit area at the top of the list in the Edit user section which was epty previously.
* here you can edit the details and click on "OK" icon. 
* you can view the edited user details in the list below.

### 4. An admin removes a user
* From the list of users you can click on the "TRASH" icon beside the edit icon on a user record.

***
