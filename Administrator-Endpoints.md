### Creating a new account with Administrator role
POST: `api/users/create-administrator`

**Request Body:**

```
{
    user: {
        name: string
        email: string
        password: string | undefined // password if dev
    },
    administrator: {
        startDate: DateTime,
        endDate: DateTime
    }
}
```


### Creating multiple accounts with Administrator role
POST: `/api/users/create-administrator/batch`

**Request Body:**

```
{
    count: number
    accounts: [
        {
            user: {
                name: string
                email: string
                password: string | undefined // password if dev
            },
            administrator: {
                startDate: DateTime,
                endDate: DateTime
            }
        }
    ]
}
```