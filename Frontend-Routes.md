Component Structure with Frontend Routes:

* `Root`
  * `App`
    * `NavBar`
      * `/`
        * `Home`
      * `/login`
        * `SessionForm`
      * `/signup`
        * `SessionForm`
      * `/users/:userId`
        * `Profile`
      * `/cart`
        * `CartIndex`
          * `CartIndexItem`
      * Would I need a search bar route if it's going to be on the header on every page?
    * `Main`
      * `/products`
        * `ProductsIndex`
      * `/category/:categoryName`
        * `ProductsIndexFilteredByCategory`
          * `ProductsIndexItem`
      * `/products/productId`
        * `ProductsIndexItem`
        * `ReviewForm`
        * `ReviewIndex`
          * `ReviewIndexItem`
    * `Footer`
