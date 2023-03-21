![movieluvers](https://user-images.githubusercontent.com/107327260/226651015-aff3f661-5aa9-4e72-987f-d9e516b864c1.png)

# Backend Routes

## Watch list

`GET /api/mywatchlists`
* Retrieve all of the watchlists created by the user

`POST /api/mywatchlists/new`
* Create a new watchlist

`UPDATE /api/mywatchlists/:id`
* Adds and removes movies to a watchlist

`DELETE /api/mywatchlists/:id`
* Delete a watchlist


## Reviews

`GET /api/movies/:id/reviews`
* Retrieve all of the reviews for a movie

`POST /api/movies/:id/new`
# Create a review for a movie

`UPDATE /api/reviews/:id`
* Edit a review

`DELETE /api/reviews/:id`
* Delete areview
 