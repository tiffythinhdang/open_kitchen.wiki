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
  * KitchensIndex
  * KitchenIndexItem
* /kitchens
* /users/:userId
  * ProfileComponent
  * ChirpForm
* /reservations/:reservationId/edit
  * ReservationForm
* /reservations/
  * ReservationsIndex
  * ReservationsIndexItem
* /favorites
   * FavoriteKitchensIndex
  * FavoriteKitchensIndexItem
