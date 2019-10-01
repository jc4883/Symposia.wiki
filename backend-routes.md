# USERS
    *GET /api/users -- returns user information
    *POST /api/users -- sign up
# SESSION
    *POST /api/session -- log in 
    *DELETE /api/session -- log out

# PROJECTS
    *GET /api/projects -- returns current user's projects
    *GET /api/projects/:id -- returns project information
    *POST /api/projects -- create new project for current user
    *PATCH /api/projects/:id -- updates project
    *DELETE /api/projects/:id -- deletes project

# TODO SET
    *GET /api/projects/:project_id/todo_sets/:id -- show all todo sets for a given project
# TODO LIST
    *GET /api/projects/:project_id/todo_lists/:id -- show todo lists for a given project 
    *POST /api/projects/:project_id/todo_lists/ -- create new todo list
    *PATCH /api/projects/:project_id/todo_lists/:id -- update todo list
    *DELETE /api/projects/:project_id/todo_lists/:id -- delete todo list
# TODO
    *GET /api/projects/:project_id/todos/:id -- show todo
    *POST /api/projects/:project_id/todos/ -- create todo 
    *PATCH /api/projects/:project_id/todos/:id -- update todo
    *DELETE /api/projects/:project_id/todos/:id -- delete todo


# MESSAGE BOARD
    *GET /api/projects/:project_id/message_boards/:id -- show message board
# MESSAGES
    *GET /api/projects/:project_id/messages/:id -- show announcement(or message) 
    *POST /api/projects/:project_id/messages/ -- create new announcement
    *PATCH /api/projects/:project_id/messages/:id -- update annoucement
    *DELETE /api/projects/:project_id/messages/:id -- delete announcement


# SCHEDULES
    *GET /api/projects/:project_id/schedules/:id -- show schedule
# SCHEDULES ENTRIES
    *GET /api/projects/:project_id/schedule_entries/:id -- show schedule entry 
    *POST /api/projects/:project_id/schedule_entries/ -- create new schedule entry
    *PATCH /api/projects/:project_id/schedule_entries/:id -- update schedule entry
    *DELETE /api/projects/:project_id/schedule_entries/:id -- delete schedule entry


# VAULT
    *GET /api/projects/:project_id/vaults/:id -- return vault information
# DOCUMENT
    *GET /api/projects/:project_id/documents/:id -- show document 
    *POST /api/projects/:project_id/documents/ -- create new document
    *PATCH /api/projects/:project_id/documents/:id -- update document
    *DELETE /api/projects/:project_id/documents/:id -- delete document


# CIRCLE -- circle is not projects-specific
    *GET /api/circles/ -- shows all circles
# PING
    *POST /api/circles/:circle_id/pings/ -- create new message
    *DELETE /api/circles/pings/:id -- delete a message 