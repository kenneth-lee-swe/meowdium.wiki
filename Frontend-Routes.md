# User-facing Routes

## `/login`
### Log in page
A logged in user will get redirected to the home page. 
This page displays a log in form.
* `GET /users/login`
* `POST /users/login`
* 'POST /users/logout'

## `/signup`
### Sign up page
A logged in user will get redirected to the home page. 
This page displays a signup form.
* `GET /users/signup`
* `POST /users/signup`

## `/` (Home page)
This page displays the feed where it shows five most recent Pawsts, their authors, subtitles, image, date posted. 
It also shows a navigation bar with login/signup or logout buttons, also a write button.
It will also have a sidebar that shows random posts that are not already shown in the feed. 
* `GET /`

## `/users/:id` (user page)
This page will show a user's posts. 
A logged in user will be able to edit/delete their own pawsts if they are on their own user page. 
A logged in user or unauthorized user will be able to view on pawsts if they are on someone else's user page. 

  * `GET /users/:id` 

## `/pawsts/new` (New Pawsts Form)
An unauthorized user will be redirected to the signin page. 
To a logged in user, this page will show a form that accepts: 
  * title
  * subtitle - optional
  * content

This page will have these routes:
  * `GET /pawsts/new`
  * `POST /pawsts` - create a pawst 
  

## `/pawsts/:id` (individual post)
This page will show the content of the article, as well as its title, subtitle, image, and author.
This page will also show the Catnips(likes) and Pawments(comments) that belongs to the pawst(post).
A logged in user will be able to catnip or pawment by clicking on the catnip icon or pawment icon. 
The logged in owner of the pawst can edit or delete the pawst content. 
  * `GET /pawsts/:id` - displays pawst
  * `POST /pawsts/:id` - edit pawst
  * `POST /pawsts/:pawstId/catnips` - like a pawst
  * `POST /catnips/:catnipId/delete` - unlike a pawst
  * `POST /pawsts/:pawstId/pawments` - add a pawment
  * `POST /pawments/:id/edit` - edit a pawment
  * `POST /pawments/:id/delete` - delete a pawment

