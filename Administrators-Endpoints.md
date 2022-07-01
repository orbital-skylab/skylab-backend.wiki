### Get all Administrators
GET: `/api/administrators`

| Query Params | Description | Optional |
| -------- | -------- | --------|
|page|Page number to retrieve|true|
|limit|Number of records to retrieve|true|

**Response Body:**
```
{
    administrators: [
        {
            id: number;
            name: string;
            email: string;
            profilePicUrl?: string;
            githubUrl?: string;
            linkedinUrl?: string;
            personalSiteUrl?: string;
            selfIntro?: string;
            administratorId: number;
            startDate: string;
            endDate: string;    
        }
    ]
}
```

### Get a single Administrator

| Request Params | Description |
| -------- | -------- | 
|adminID|ID of Administrator in the Student table|

**Response Body:**
```
{
    administrator: {
        id: number;
        name: string;
        email: string;
        profilePicUrl?: string;
        githubUrl?: string;
        linkedinUrl?: string;
        personalSiteUrl?: string;
        selfIntro?: string;
        administratorId: number;
        startDate: string;
        endDate: string;    
    }
}
```

### Create a new account with Administrator role
POST: `/api/users/create-administrator`

**Request Body:**
```
{
    user: {
        email: string,
    },
    administrator: {
        startDate: string;
        endDate: string;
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

### Add an Administrator role to an existing account
POST: `/api/users/:userId/administrator`

**Request Body:**
```
{
    administrator: {
        startDate: string;
        endDate: string;
    }
}
```