# USERS
    *GET /api/users
    *POST /api/users
# SESSION
    *POST /api/session
    *DELETE /api/session

# PROJECTS
    *GET /api/:user_id/projects
    *GET /api/:user_id/projects/:id
    *POST /api/:user_id/projects
    *PATCH /api/:user_id/projects/:id
    *DELETE /api/:user_id/projects/:id

# TODO SET   --- In BaseCamp, "projects" is replaced with "buckets"
    *GET /api/:user_id/projects/:project_id/todo_sets/:id
# TODO LIST
    *GET /api/:user_id/projects/:project_id/todo_lists/:id
    *POST /api/:user_id/projects/:project_id/todo_lists/
    *PATCH /api/:user_id/projects/:project_id/todo_lists/:id
    *DELETE /api/:user_id/projects/:project_id/todo_lists/:id
# TODO
    *GET /api/:user_id/projects/:project_id/todos/:id 
    *POST /api/:user_id/projects/:project_id/todos/
    *PATCH /api/:user_id/projects/:project_id/todos/:id 
    *DELETE /api/:user_id/projects/:project_id/todos/:id


# MESSAGE BOARD
    *GET /api/:user_id/projects/:project_id/message_boards/:id
# MESSAGES
    *GET /api/:user_id/projects/:project_id/messages/:id 
    *POST /api/:user_id/projects/:project_id/messages/
    *PATCH /api/:user_id/projects/:project_id/messages/:id 
    *DELETE /api/:user_id/projects/:project_id/messages/:id


# SCHEDULES
    *GET /api/:user_id/projects/:project_id/schedules/:id
# SCHEDULES ENTRIES
    *GET /api/:user_id/projects/:project_id/schedule_entries/:id 
    *POST /api/:user_id/projects/:project_id/schedule_entries/
    *PATCH /api/:user_id/projects/:project_id/schedule_entries/:id 
    *DELETE /api/:user_id/projects/:project_id/schedule_entries/:id


# VAULT
    *GET /api/:user_id/projects/:project_id/vaults/:id
# DOCUMENT
    *GET /api/:user_id/projects/:project_id/documents/:id 
    *POST /api/:user_id/projects/:project_id/documents/
    *PATCH /api/:user_id/projects/:project_id/documents/:id 
    *DELETE /api/:user_id/projects/:project_id/documents/:id


# CIRCLE -- circle is not projects-specific
    *GET /api/:user_id/circles/
# PING
    *POST /api/circles/pings/
    *DELETE /api/circles/pings/:id