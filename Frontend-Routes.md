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
      * `/collections/:categoryName`
        * `ProductIndex`
          * `ProductIndexItem`
      * `/products/:productName`
        * `ProductShow`
        * `ReviewForm`
        * `ReviewIndex`
          * `ReviewIndexItem`
    * `Footer`
