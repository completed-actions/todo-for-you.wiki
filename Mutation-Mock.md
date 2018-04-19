[[Home]]

### Создание юзера
```
mutation {
  createUser(input: {
    login: "gary",
    avatarUrl: "httd://dfs",
    firstName: "Gary",
    lastName: "Smith",
    birthday: "22-05-1960",
    sex: "male",
    email: "garu@gmail.com",
    token: "fre43dew"
  }) {
    id
    login
    sex
  }
}
```

### Создание Todo у User с нужным ID
```
mutation {
  createTodo(userId: 1, input: {
    title: "Нормальный режим"
    priority: 4
    createAt: 1255323
  }) {
    id
    title
    tasks {
      id
    }
  }
}
```

### Создание Task у Todo с нужным ID
```
mutation {
  createTask(todoId: 1, input: {
    title: "Встать в 8 утра"
    isComplete: false
  }) {
    id
    title
    isComplete
  }
}
```