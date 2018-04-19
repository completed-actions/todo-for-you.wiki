[[Home]]
### Показать всех пользователей

```
{
  users {
    id
    login
    firstName
    lastName
    birthday
    email
    sex
    friends {
      id
    }
    token
    todos {
      id
      title
      priority
      createAt
      tasks {
        id
        title
        isComplete
      }
    }
  }
}
```

### Посмотреть User с нужным ID
```
query {
  user(id: 1) {
    id
    login
    firstName
    lastName
    birthday
    email
    sex
    friends {
      id
    }
    todos {
      title
      priority
      createAt
      tasks {
        title
        isComplete
      }
    }
  }
}
```