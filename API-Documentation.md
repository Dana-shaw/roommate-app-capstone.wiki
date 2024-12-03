# API-Routes

## User

* A logged in user may view their assigned chores and due expenses on a dashboard
  
  * `GET /api/user/chores`
  * `GET /api/user/expenses`


## Chores

* Any user may view the chores for the household
  
  * `GET /api/chores`

* A logged in user may post, edit, mark as complete, or delete a chore

  * `POST /api/chores`
  * `PATCH /api/chores/:id`
  * `DELETE /api/chores/:id`

## Expenses

* Any user may view the expenses for the household

  * `GET /api/expenses`

* A logged in user may post, edit, mark as paid, or delete an expense

  * `POST /api/expenses`
  * `PATCH /api/expenses/:id`
  * `DELETE /api/expenses/:id`
