Components organized as follows:

* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /login
  *SessionForm
* /signup
  * SessionForm
* /:user_id/projects
  * ProjectIndex
    * ProjectIndexItem
* /:user_id/projects/:project_id/todo_lists/:id
  * TodoListIndex
    * TodoListIndexItem
  * TodoForm(?Create form on todo_list page?)
* /:user_id/projects/:project_id/todos/:id 
  * TodoForm(?)
* /:user_id/projects/:project_id/message_boards/:id
  * MessageIndex
    * MessageIndexItem
* /:user_id/projects/:project_id/messages/:id 
  * MessageShow
* /:user_id/projects/:project_id/schedules/:id
  * Calendar
  * CreateEventForm
* /:user_id/projects/:project_id/vaults/:id
  * DocumentIndex
    * DocumentIndexItem
* /:user_id/projects/:project_id/documents/:id 
  * DocumentShow
* :user_id/circles/ (?pings created on CircleShow page?)
  * CircleShow
