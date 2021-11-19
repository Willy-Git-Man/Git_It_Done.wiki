
## `Log in page`
This page displays a log in form.
* `GET /users/login`
* `POST /users/login`

## `Register`
This page displays a registration form.
* `GET /users/register`
* `POST /users/register`

## `Display and Create Lists`
This page displays all the lists of a logged in user.
The post route allows the user to create a new list.
* `GET /lists` 
* `POST /lists`

## `Display and Create Tasks`
This page displays the tasks associated with a particular list.
The post route allows the user to create a new task in a list.
* `GET /lists/:listId`
* `POST /lists/:listId`

## `Edit Lists`
This page displays the form to edit the name of a list. The post route allows the user to save the new name.
* `GET /lists/:listId/edit`
* `POST /lists/:listId/edit`

## `Delete Lists`
This route is used to delete a specific list.
* `GET lists/:listId/delete`

## `Show task information`
This page displays all the details of a selected task.
* `GET lists/:listId/:taskId`

## `Edit task information`
This page displays the form to edit the information (name, status, due date, and notes) of a task. The post route allows the user to save the new details and mark a task as complete.
* `GET /lists/:listId/edit`
* `POST /lists/:listId/edit`

## `Change task status`
This route marks completed tasks as incomplete. Incomplete tasks can be edited; completed tasks can only be marked as incomplete or deleted.
* `GET /lists/:listId/incomplete`

## `Delete task`
This route is used to delete a specific task.
* `GET lists/:listId/delete`

## `Search for tasks`
This route allows the user to search for tasks in the database and shows a page with matching tasks.
* `GET search`
