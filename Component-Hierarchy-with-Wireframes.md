React Component Hierarchy with Wireframes

# **General**
## * App 
  * `NavBar`
  * `MainPage` (all other Components are rendered inside here)
  * `Footer`

## **Users**
## (Sign Up / Log In)

## * Nav Bar 
  * Components
     * `SessionFormContainer` 
     * `SessionForm` 
     *  State: `session`
     *  Route: `/#/login`

## * Main Page 
  * Components
    * `UserFormContainer` 
    * `UserForm`
    * State: `users`
    * Route: `/#/signup`

![login page](https://raw.githubusercontent.com/Meenakshi-Anand/Facebook-Clone/master/design_docs/LoginPage.jpg)


## * Logout 
  * Components
     * `SessionFormContainer` 
     * `SessionForm` 
     *  State: `session`
     *  Route: `/#/logout`

![logout page](https://raw.githubusercontent.com/Meenakshi-Anand/Facebook-Clone/master/design_docs/logout.jpg)

## **Profiles and Friendship** 

## * Add Friend 

* ProfileViewContainer
  * Components
    * `AddFriendFormContainer` 
    * `AddFriendForm`
    * State: `users`
    * Route: `/#/users/:userId`

* PostIndex (of Profile )
 * Components
   * `PostIndex` + `PostIndexContainer`
   * `PostIndexItems`
   * State: `users` `posts`
   * Route: `/#/users/:userId`
![ProfilePage](https://raw.githubusercontent.com/Meenakshi-Anand/Facebook-Clone/master/design_docs/Profile.jpg)

## Approve / Reject Friend Request 

* Nav Bar
  * Components
    * `AddFriendFormContainer` 
    * `AddFriendForm`
    * State: `users`
    * Route: `/#/users/:userId`
  

![FriendRequests](https://raw.githubusercontent.com/Meenakshi-Anand/Facebook-Clone/master/design_docs/FriendRequests.jpg)

## **Comments And Posts**

## *Posts
 * Components
   * `PostIndex` + `PostIndexContainer`
   * `PostIndexItems`
   * `PostShow` + `PostShowContainer`
   * `Post Form` + `CreatePostContainer` + `EditPostContainer`
   * State: `users` `posts`
   * Route: `/#/users/:userId`

## * Comments
  * Components
   * `PostShowContainer`
   * `Comments Form` + `CreateCommentContainer` + `EditCommentContainer`
   * State: `users` `posts` `comments`
   * Route: `/#/users/:userId/posts/:postId/comments`
![posts](https://raw.githubusercontent.com/Meenakshi-Anand/Facebook-Clone/master/design_docs/FriendsProfile.jpg)

## **NewsFeed**

* Components
   * `NewsFeedShowContainer`
   * `NewsFeedShow`
   * State: `users` `posts`
   * Route: `/#/users/:userId/newsFeed`

![homepage](https://raw.githubusercontent.com/Meenakshi-Anand/Facebook-Clone/master/design_docs/HomePage.jpg)