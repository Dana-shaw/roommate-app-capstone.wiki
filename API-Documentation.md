# API-Routes

## User

* A logged in user may view their assigned chores and due expenses on a dashboard
  
  * `GET /api/user/chores`
```js
        {
           id: 1,
           name: "",
           dueDate: "",
           isCompleted: false
         }
```
           

  * `GET /api/user/expenses`


## Chores

* A logged in user may view, post, edit, mark as complete, or delete a chore

  * `GET /api/chores`
  * `POST /api/chores`
  * `PATCH /api/chores/:id`
  * `DELETE /api/chores/:id`

## Expenses

* A logged in user may view, post, edit, mark as paid, or delete an expense

  * `GET /api/expenses`
  * `POST /api/expenses`
  * `PATCH /api/expenses/:id`
  * `DELETE /api/expenses/:id`
