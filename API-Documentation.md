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
```js
        {
           id: 1,
           name: "",
           category: {
             id: 1,
             name: ""
           },
           amountDue: 00.00,
           isPaid: false
         }
```

## Chores

* A logged in user may view, post, edit, mark as complete, or delete a chore

  * `GET /api/chores`
```js
        {
           id: 1,
           ownerId: 1,
           name: "",
           assignedTo: 2,
           dueDate: "",
           isCompleted: false
         },
```

  * `POST /api/chores`
```js
        {
           name: "",
           assignedTo: 0,
           dueDate: "",
           isCompleted: false
         },
```

  * `PATCH /api/chores/:id`
```js
        {
           name: "",
           assignedTo: 0,
           dueDate: "",
         },
```

```js
        {
           isCompleted: false
         },
```

  * `DELETE /api/chores/:id`
```js
        { message: "successfully deleted" }
```


## Expenses

* A logged in user may view, post, edit, mark as paid, or delete an expense

  * `GET /api/expenses`
```js
        {
           id: 1,
           ownerId: 1,
           name: "",
           category: {
             id: 1,
             name: ""
           },
           assignedTo: 2,
           billTotal: 00.00,
           amountDue: 00.00,
           isPaid: false
         },
```

  * `POST /api/expenses`
```js
        {
           name: "",
           category: {
             id: 1,
             name: ""
           },
           assignedTo: 0,
           billTotal: 00.00,
           amountDue: 00.00,
           isPaid: false
         },
```

  * `PATCH /api/expenses/:id`
```js
        {
           name: "",
           category: {
             id: 1,
             name: ""
           },
           assignedTo: 0,
           billTotal: 00.00,
           amountDue: 00.00,
         },
```

```js
        {
           isPaid: false
         },
```

  * `DELETE /api/expenses/:id`
```js
        { message: "successfully deleted" }
```
