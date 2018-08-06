The components are organized as follows:
* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer
The following routes, defined in App, will render components between NavBar and Footer.
* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /groups/:groupid
  * Profile Component
  * Event Index
    * EventIndexItem
* /group/new
  * GroupForm
* /user/:userid
  * Profile Component
  * Group Index
    * GroupIndexItem