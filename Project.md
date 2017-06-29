# Press-Portal - a one-stop portal for all latest news
![My Unicorn](http://oumeima.org/wp-content/uploads/2017/01/media-press-graphic.jpg)
## Problem Statement:  
To create a fully functional Web application on a comprehensive resource for global news updates. The web-application must have at least 2 types of users that will use your application. Also, special use cases for an admin role should be included. Anonymous user must also be able to access basic features. Implement a data model and user interface that will support a set of use cases and features.
### Data-Model must have -
* User to user relationship 
* User to domain object relationship 
* Domain to domain relationship 
* One to many relationships 
* Many to many relationships

### Following features must be supported:
Login/Register, Home-Page, Profile, Search/Search Details, Web Service, Social Networking, Details Page

## Proposed Solution: 
### Domain Objects: 
1. *Post* 
2. *Comments*
3. *Categories/Broadcasters (on Search Page, and Home Page)*


### Users:
1. Admin
2. Reader
3. Publisher
4. Anonymous

### Use Cases:
I.Publishers can- 
1. Add posts to their blog
2. Can manage their posts. 
3. Check-out posts from other publishers' and popular broadcasters.
4. Manage their profile
5. Check his subscribers

II.Readers can-
1. Subscribe to publishers
2. Save the posts by publishers/broadcasters.
3. Comment on those posts.
4. Follow other Readers.
5. Check who is following them.
6. Manage their profile

III. Admin can-
1. See all the registered users' info (Readers and Publishers).
2. See all the posts added by Publishers.
3. See all the comments on the posts.
4. Delete any user/post/comment.
5. Update user's info.
6. Create a new user.

IV. Anonymous User can-
1. Read the popular content from homepage. 
2. Search popular content by famous broadcasters.
3. Can login/register.

Domain Object to Domain Object relations:
1. Comments can be added to posts.
2. Comments can be deleted from posts.
3. News Category has many posts at homepage.
4. Broadcaster has any posts. 
