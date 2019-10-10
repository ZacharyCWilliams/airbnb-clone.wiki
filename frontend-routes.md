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
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/listings`
  * ListingIndex
    * ListingIndexItem
* `/listings/[:listingId]`
  * ListingsShow
* listings/new
  * CreateListingForm
   * listings/[listingId]/edit
  *EditListingForm
* `/users/:userId`
  * ProfileComponent

protected vs unprotected (user has access?)