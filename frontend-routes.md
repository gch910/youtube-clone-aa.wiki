User-facing routes

# `/login`

### Log in page
This page displays a log in form
* `GET /login`
* `POST /login`

# `/signup`
This page displays a signup form.
### Sign up page
* `GET /signup`
* `POST /signup`

# `/` (user home)
This page displays videos by category
* /`

#`/categories`
Shows a list of video categories

#`/videos/categories/:categoryId`
Shows a list of videos that match selected category

#`/users`
Shows a list of users and the ability to navigate to their page

# `/videos/:videoId`
Goes to video page with that id


#/videos/:videoId/:userId
This page will display a specific video that a user has uploaded - options to edit or delete

#/videos/:upload
Page for logged in user to upload video

#/my-profile/:userId
This page will display the home page for the logged in user's profile - extended options to upload etc.

#/users/:userId
This page will display the home page for a user profile - videos displayed on this page









# `/`
* `GET /restaurants`
* `GET /restaurants/want-to-visit`
* `GET /restaurants/:id`
* `POST /restaurants/:id/comments`
* `DELETE /comments/:id`