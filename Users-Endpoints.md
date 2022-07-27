### Get all users
GET: `/api/users`
- Admin only

| Query Params | Description | Optional |
| -------- | -------- | -------- |
| cohortYear     | Cohort year of the projects      | false     |
| role     |  Users that are a specific role for the current specified cohort year (Returns all roles if unspecified) Valid Roles: ["Student", "Mentor", "Adviser"]   | true     |
| page     | Offset of the records to return (For pagination)     | true     |
| limit     | Limit of the records to return (For pagination)     | true     |
| search     | Query to search for users via the student names      | true     |

**Response Body:**
```
{
    users: [
        {
            id: number;
            name: string;
            email: string;
            profilePicUrl?: string;
            githubUrl?: string;
            linkedinUrl?: string;
            personalSiteUrl?: string;
            selfIntro?: string;
            student: {
                ...
            },
            adviser: {
                ..
            },
            mentor: {
                ...
            },
            facilitator: {
                ...
            },
        }
    ]
}
```

### Get all lean users (name and user ID)
GET: `/api/users/lean`

| Query Params | Description | Optional |
| -------- | -------- | -------- |
| cohortYear     | Cohort year of the projects (Returns users from all cohorts if unspecified)      | true     |
| role     |  Users that are a specific role for the current specified cohort year (Returns users with any role if unspecified)   | true     |
| excludeRole | Users of that role to exclude from the list | true |

Either provide:
1. cohortYear and role
2. cohortYear and excludeRole

**Response Body:**
```
{
    users: [
        {
            id: number;
            name: string;
            student: {
                ...
            },
            adviser: {
                ..
            },
            mentor: {
                ...
            },
            administrator: {
                ...
            }
        }
    ]
}
```


### Update a user 
PUT: `/api/users/:userId`

**Request Body:**
```
{
    user: {
        name?: string;
        email?: string;
        profilePicUrl?: string;
        githubUrl?: string;
        linkedinUrl?: string;
        personalSiteUrl?: string;
        selfIntro?: string;
    }
}
```

### Adding multiple roles to existing accounts
PUT: `/api/users/:role`

Request Parameter:
role: "Students" | "Advisers" | "Mentors" | "Administrators" (not optional)

**Request Body:**
```
{
    cohortYear: number,
    userIds: number[],
}
```


### Delete a user 
DELETE: `/api/users/:userId`