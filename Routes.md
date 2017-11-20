## Frontend Routes
* `/homepage`

* `/profile/:userId` - shows user's dashboard and feed

* `/beers` - show's list feed of beer check-ins
* `/beers/:beerId` - specific beer's show page
* `/beers/:beerId/review` - specific beer's reviews
* `/beers/:beerId/review/new` - new review for beer

* `/breweries` - brewery list
* `/breweries/:breweryId` -show page of brewery
* `/breweries/:breweryId/review` - specific brewery's reviews
* `/breweries/:breweryId/review/new` - new review for brewery 

## API Endpoints
### Users
* `GET api/users` - return user information
* `POST api/users` - create user

### Beers
* `GET api/beers` - return beer list 
* `GET api/beers/:id` - return beer
* `GET api/beers/:id/reviews` - return beer reviews
* `GET api/beers/:id/reviews/:id` - return beer review
* `PATCH api/beers/:id/reviews/:id` - edit beer review
* `DELETE api/beers/:id/reviews/:id` - delete beer review

### Breweries
* `GET api/breweries` - return brewery list
* `GET api/breweries/:id` - return brewery
* `GET api/breweries/:id/reviews` - return brewery reviews
* `GET api/breweries/:id/reviews/:id` - return brewery review
* `PATCH api/breweries/:id/reviews/:id` - edit brewery review
* `DELETE api/breweries/:id/reviews/:id` - delete brewery review
