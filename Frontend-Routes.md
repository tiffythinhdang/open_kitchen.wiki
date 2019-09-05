_Our components are organized as follows:_

* **Root**
  * **App**
    * **NavBar**
    * **Main** : most react components go here
    * **Footer**


_The following routes, defined in App, will render components between NavBar and Footer_.

* /
  * Splash

* /login
  * SessionForm

* /signup
  * SessionForm

* /search
  * SearchBar
  * FilterSection
  * KitchensIndex
  * KitchensIndexItem

* /kitchens/:kitchenId
  * KitchenDetailView
  * ReservationForm
  * CommentsIndex
  * CommentsIndexItem

* /users/:userId
  * ProfileComponent
  * UserForm

* /reservations/:reservationId/edit
  * ReservationForm

* /reservations/
  * ReservationsIndex
  * ReservationsIndexItem

* /favorites
  * FavoriteKitchensIndex
  * FavoriteKitchensIndexItem
