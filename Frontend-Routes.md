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
The post route allows the user to create a new list.
* `GET /lists` 
* `POST /lists`

## `lists/:listId`
This page displays the tasks associated with a particular list.
The post route allows the user to create a new task in a list.
* `GET /lists/:listId`
* `POST /lists/:listId`

## `lists/:listId/:taskId`
This page displays all the details of a selected task.
* `GET lists/:listId/:taskId`

