## Organization for Frontend Components:
* `Root`
   * `App`
      * `NavSidebar`
          * `NavLinks`
      * [ MainComponent ]


## If not Logged in: 
* `/login`
   * `SessionForm`
* `/signup`
   * SessionForm

## Either:
* `/`
   * `ProductIndex`
   * `ProductIndexItem`
   * `SearchBar`
* `/product/productId`
   * `ProductIndexItem`
   * `ReviewsItemIndex`
* `/cart`
   * `ProductIndex`
      * `ProductIndexItem`
* `/reviews/new`
   * `ProductItemIndex`
   * `ReviewForm`
* `/reviews`
   * `ProductItemIndex`
   * `ReviewsItemIndex`

## If Logged in:
* `/users/:user_id`
    * `UserInfo`

## Modals:
* profileDetails
* language

## Bonus: 
* `/product/productId`
   * QuestionsItemIndex
* `/questions`
   * QuestionsItemIndex
   * QuestionsSearchBar
* `/questions/new`
   * ProductIndexItem
   * QuestionForm
   * QuestionsItemIndex



