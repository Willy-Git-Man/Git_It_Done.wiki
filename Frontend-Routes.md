## `/Login`

## `Log in page`
This page displays a log in form.
* `GET /users/login`
* `POST /users/login`

## `Register`
This page displays a registration form.
* `GET /users/register`
* `POST /users/register`

## `Lists`
This page displays all the lists of a logged in user.
* `GET /lists` 
This POST route allows the user to create a new list.
* `POST /lists`

## `lists/:listId`
This page displays the tasks associated with a particular list.
* `GET /lists/:listId`
This POST route allows the user to create a new task in a list.
* `POST /lists/:listId`

## `lists/:listId/:taskId`
This page displays all the details of a selected task.
* `GET lists/:listId/:taskId`

