# Frontend Routes

***

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Main`
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * Splash
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/listings`
  * `HomeIndex`
    * `HomeIndexItem`
* `/listings/new`
  * `HomeForm`
* `/listings/:home_id`
  * `HomeShow`
  * `ReviewForm`
* `/listings/:home_id/edit`
  * `HomeEdit`
