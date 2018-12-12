# The component hierarchy:
* `Root`
    * `App`
        * `NavBar`
        * `Body`
        * `Floater` (the bottom floating buttons to add a pin, etc. only visible to logged in users)

Inside of `Body`

* `/`
    * DiscoveryFeed (Redirect to login if not logged in)
         * BoardIndexItem

* `/login`
    * SessionForm

* `/signup`
     * SessionForm

* `users/:username`
    * SecondaryHeader
    * BoardIndex
        *BoardIndexItem

* `/boards/:boardTitle`
    * SecondaryHeader
        * BoardIndex
            *BoardIndexItem

* `/boards/new`
    * BoardForm

* `/boards/:boardId/edit`
    * BoardForm


* `/pins/:pinId`
    * FloatingPinHeader
    * PinShow

* `/pins/new`
    * PinForm

