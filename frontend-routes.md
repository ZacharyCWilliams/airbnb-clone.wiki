# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * `Homes` (feed)
    * `Listing` (listing/home profile)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * Splash
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/homes`
  * HomeIndex
    * HomeIndexItem
* `/users/:userId`
  * ProfileComponent
