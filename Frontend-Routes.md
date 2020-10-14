Component Structure with Frontend Routes:

* `Root`
  * `App`
    * `Header`
      * `/`
        * `Home`
      * `/login`
        * `SessionForm`
      * `/signup`
        * `SessionForm`
      * `/account`
        * `User's Profile`
      * `/cart`
        * `CartIndex`
          * `CartIndexItem`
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
