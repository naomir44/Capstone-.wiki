## API Documentation

### Authentication

#### Sign Up

-   **Endpoint**: `POST /auth/signup`
-   **Request Body**:

   {
  "name": "John Doe",
  "username": "johndoe",
  "email": "john@example.com",
  "password": "password123"
}

-   **Response**:

  {
  "id": 1,
  "name": "John Doe",
  "username": "johndoe",
  "email": "john@example.com"
}

#### Log In

-   **Endpoint**: `POST /auth/login`
-   **Request Body**:

  {
  "email": "john@example.com",
  "password": "password123"
}


-   **Response**:

{
  "id": 1,
  "name": "John Doe",
  "username": "johndoe",
  "email": "john@example.com",
  "token": "jwt-token"
}

### Demo User

**Demo User Credentials**:
{
  "email": "demo@aa.io",
  "password": "password"
}

#### Log Out

-   **Endpoint**: `POST /auth/logout`
-   **Response**:

 {
  "message": "Logged out successfully"
}


### Group Management

#### Create Group

-   **Endpoint**: `POST /groups`
-   **Request Body**:

{
  "name": "Group Name",
  "members": [
    {
      "user_id": 1,
      "role": "admin"
    },
    {
      "user_id": 2,
      "role": "member"
    }
  ]
}

-   **Response**:

{
  "id": 1,
  "name": "Group Name",
  "created_by": 1,
  "members": [
    {
      "id": 1,
      "user_id": 1,
      "group_id": 1,
      "role": "admin"
    },
    {
      "id": 2,
      "user_id": 2,
      "group_id": 1,
      "role": "member"
    }
  ]
}

#### View Groups

-   **Endpoint**: `GET /groups`
-   **Response**:

 [
  {
    "id": 1,
    "name": "Group Name",
    "created_by": 1
  },
  {
    "id": 2,
    "name": "Another Group Name",
    "created_by": 1
  }
]


#### Update Group

-   **Endpoint**: `PUT /groups/{group_id}`
-   **Request Body**:

  {
  "name": "New Group Name"
}

-   **Response**:

    {
  "id": 1,
  "name": "New Group Name",
  "created_by": 1
}

#### Delete Group

-   **Endpoint**: `DELETE /groups/{group_id}`
-   **Response**:

 {
  "message": "Group deleted successfully"
}


### Expense Management

#### Add Expense

-   **Endpoint**: `POST /groups/{group_id}/expenses`
-   **Request Body**:

  {
  "description": "Dinner",
  "amount": 100.00,
  "date": "2023-01-01",
  "payer_id": 1,
  "split_method": "equal"
}

-   **Response**:

   {
  "id": 1,
  "group_id": 1,
  "description": "Dinner",
  "amount": 100.00,
  "date": "2023-01-01",
  "payer_id": 1,
  "split_method": "equal"
}

#### View Expenses for a Group

-   **Endpoint**: `GET /groups/{group_id}/expenses`
-   **Response**:

  [
  {
    "id": 1,
    "group_id": 1,
    "description": "Dinner",
    "amount": 100.00,
    "date": "2023-01-01",
    "payer_id": 1,
    "split_method": "equal"
  },
  {
    "id": 2,
    "group_id": 1,
    "description": "Lunch",
    "amount": 50.00,
    "date": "2023-01-02",
    "payer_id": 1,
    "split_method": "equal"
  }
]


#### Update Expense

-   **Endpoint**: `PUT /groups/{group_id}/expenses/{expense_id}`
-   **Request Body**:

   {
  "description": "Lunch",
  "amount": 50.00,
  "date": "2023-01-01",
  "payer_id": 1,
  "split_method": "equal"
}


-   **Response**:

  {
  "id": 1,
  "group_id": 1,
  "description": "Lunch",
  "amount": 50.00,
  "date": "2023-01-01",
  "payer_id": 1,
  "split_method": "equal"
}

#### Delete Expense

-   **Endpoint**: `DELETE /groups/{group_id}/expenses/{expense_id}`
-   **Response**:

{
  "message": "Expense deleted successfully"
}

### Member Management

#### Add Member to Group

-   **Endpoint**: `POST /groups/{group_id}/members`
-   **Request Body**:

{
  "email": "member@example.com",
  "role": "member"
}

-   **Response**:

  {
  "id": 1,
  "user_id": 2,
  "group_id": 1,
  "role": "member"
}

#### View Members in Group

-   **Endpoint**: `GET /groups/{group_id}/members`
-   **Response**:

  [
  {
    "id": 1,
    "user_id": 2,
    "group_id": 1,
    "role": "member"
  },
  {
    "id": 2,
    "user_id": 3,
    "group_id": 1,
    "role": "admin"
  }
]

#### Update Member Role

-   **Endpoint**: `PUT /groups/{group_id}/members/{member_id}`
-   **Request Body**:

  {
  "role": "admin"
}

-   **Response**:

  {
  "id": 1,
  "user_id": 2,
  "group_id": 1,
  "role": "admin"
}

#### Remove Member from Group

-   **Endpoint**: `DELETE /groups/{group_id}/members/{member_id}`
-   **Response**:

{
  "message": "Member removed successfully"
}

### Balance Calculation

#### Calculate Balances

-   **Endpoint**: `GET /groups/{group_id}/balances`
-   **Response**:

 [
  {
    "user_id": 1,
    "balance": 50.00
  },
  {
    "user_id": 2,
    "balance": -50.00
  }
]


#### View Individual Balances

-   **Endpoint**: `GET /users/{user_id}/balances`
-   **Response**:

  [
  {
    "group_id": 1,
    "balance": 50.00
  },
  {
    "group_id": 2,
    "balance": -20.00
  }
]
