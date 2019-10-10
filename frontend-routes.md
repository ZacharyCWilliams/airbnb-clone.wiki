# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * `Listings` (feed)
    * `Listing` (listing/home profile)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * Splash
* `/login` (unprotected)
  * SessionForm
* `/signup` (unprotected)
  * SessionForm
* `/homes` (unprotected)
  * HomeIndex
    * HomeIndexItem
* `/homes/:homeId` (protected)
  * HomesShow
* `listings/new` (protected)
  * CreateHomeForm
* `homes/:listingId/edit` (protected)
  * EditHomeForm
* `/users/:userId` (protected)
  * ProfileComponent

protected vs unprotected (user has access?)