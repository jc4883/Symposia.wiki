```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Mr. Emperion",
        authored_projects: [1],
        authored_todos: [1],
        authored_deadlines: [1],
        authored_documents: [1],
        followed_lists: [1],
        followed_schedules: [1],
        followed_boards: [1],
        toolbar_id: [1],
        projects: [1],
      }
    },
    project: {
      1: {
        id: 1,
        user_id: 1,
      }
    },
    tooldbar: {
      1: {
        id: 1,
        user_id: 1,
      }
    },
    todo: {
      1: {
        id: 1,
        body: "This is my only todo",
        author_id: 1,
        todo_list_id: 1
      }
    },
    todo_list: {
      1: {
        id: 1,
        following_users: [1],
        todos: [1],
      }
    },
    announcement: {
      1: {
        id: 1,
        following_users: [1],  
        board_id: 1,
      }
    },
    board: {
      1: {
        id: 1,
        following_users: [1],
        announcements: [1],
      }
    },
    deadline: {
      1: {
        id: 1,
        schedule_id: 1,
        deadline_time: 2018-9-7-22:11,
        event_name: "Eat cake",
        event_description: "We will eat cake with each other",
      }
    },
    schedule: {
      1: {
        id: 1,
        following_users: [1],
        deadlines: [1],
      }
    },
    document: {
      1: {
        id: 1,
        document_list_id: 1,
        document_url: "hello.docx"
      }
    },
    document_list: {
      1: {
        id: 1,
        documents: [1],
        following_users: [1],
      }
    },
    message: {
      1: {
        id: 1, 
        chat_id: 1,
        body: "Hey Peter",
        created_at: 2018-9-7-22:11,
        author_id: 1
      }
    },
    chat: {
      1: {
        id: 1,
        following_users: [1],
        messages: [1],
      }
    },
  },
  errors: {
    login: ["Invalid username/password"],
    invalid_field: ["Field Incomplete"],
  }
}

```