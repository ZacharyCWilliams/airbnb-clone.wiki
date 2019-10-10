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
* `/listings` (protected)
  * ListingIndex
    * ListingIndexItem
* `/listings/:listingId` (protected)
  * ListingsShow
* `listings/new` (protected)
  * CreateListingForm
   * `listings/:listingId/edit`
     * EditListingForm
* `/users/:userId` (protected)
  * ProfileComponent

protected vs unprotected (user has access?)