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
      * `/collections/:categoryName`
        * `ProductsIndexFilteredByCategory`
          * `ProductsIndexItem`
      * `/products/:productId`
        * `ProductShow`
        * `ReviewForm`
        * `ReviewIndex`
          * `ReviewIndexItem`
    * `Footer`
