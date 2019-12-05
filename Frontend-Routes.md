#Frontend Routes

## Components

* `Root`
  * `App`
    * `Navbars`
      * `Top Nav Bar`
      * `Mid Nav Bar`
    * `Main Component` (note: What is this supposed to represent? All the components that are not in `Navbars`/`Footer`?)
    * `Footer` 

## Routes

* `/`
  * `SessionForm`

* `/feed`
  * `ImageIndex`
    * `ImageIndexItem`

* `/users/:userID`
  * `ProfileComponent`
  * `ImageIndex`
    * `ImageIndexItem`

* `/images/new`
  * `ImageForm`

* `/images/:imageId`
  * `ImageShow`
  * `CommentIndex`
    * `CommentIndexItem`
