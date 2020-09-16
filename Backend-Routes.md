# HTML
* ```GET / StaticPagesController#root```

# API Endpoints

### Users
* ```GET /api/users/:id``` Returns the users profile page. _The Show controller._
* ```POST /api/users``` Returns the sign up page for the user. _User Create controller._

### Sessions
* ```POST /api/session``` - Used to login. _Session Create Controller_
* ```DELETE /api/session``` - Used to logout. _Session Delete Controller_

### Spots
* ```GET /api/spot``` - Returns the listings of all spots _Spots Index Controller_
* ```GET /api/spot/:id``` - Returns a spots listing. _Spots Show Controller_
* ```POST /api/spot/``` - Creates a spot listing for the user. _Spots Create controller_
* ```PATCH /api/spot/:id``` - Allows the user to edit his spot listing. _Spots Update controller_
* ```DELETE /api/spot/:id``` - Deletes a spot posting User has made. _Spots controller_

### Reservations
* ```GET /api/users/:id/reservations``` - Returns a listing of all the users reservations.
* ```POST /api/spots/:id/reservations``` - Creates a reservation for the spot.
* ```PATCH /api/spots/:id/reservations/:id``` - Updates the reservation for the spot. 
* ```DELETE /api/spots/:id/reservations/:id```- Deletes the reservation for the spot.

### Reviews 
* ```GET /api/spot/:id/reviews``` - Returns all the reviews for a spot _Reviews Show Controller_
* ```POST /api/spot/:id/review``` - Creates a new review for a spot _Review Create Controller_
* ```PATCH /api/spot/:id/review``` - Updates a review for a spot _Review Update Controller_
* ```DELETE /api/spot/:id/review ```- Deletes a review for a spot _Review Delete Controller_
