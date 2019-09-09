# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar` (`Splash` don't have NavBar)
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `BusinessIndex`
  * `BusinessIndexItem`
* `/businesses`
  * `BusinessIndexComponent`
  * `BusinessMapComponent`
* `/businesses/:businessId`
  * `BusinessShowComponent`
  * `ReviewsIndexComponent`
  * `BusinessMapComponent`
* `/businesses/:businessId/review/new`
  * `ReviewFormComponent`
* `/businesses/:businessId/review/edit`
  * `ReviewFormComponent`

