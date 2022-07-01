### Get all mentors
GET: `/api/mentors`

| Query Params | Description | Optional |
| -------- | -------- | --------|
|cohortYear|Cohort year of the mentors|true|
|page|Page number to retrieve|true|
|limit|Number of records to retrieve|true|


**Response Body:**
```
{
    mentors: [
        {
            id: number;
            name: string;
            email: string;
            profilePicUrl?: string;
            githubUrl?: string;
            linkedinUrl?: string;
            personalSiteUrl?: string;
            selfIntro?: string;
            mentorId: number;
            cohortYear: number;
            projectIds: number[];
        }
    ]
}
```

### Get a single mentor
GET: `/api/mentors/:mentorId`

**Response Body:**
```
{
    mentor: {
        id: number;
        name: string;
        email: string;
        profilePicUrl?: string;
        githubUrl?: string;
        linkedinUrl?: string;
        personalSiteUrl?: string;
        selfIntro?: string;
        mentorId: number;
        cohortYear: number;
        projectIds: number[];
    }
}
```


### Creating a new account with Mentor role
POST: `/api/users/create-mentor`

**Request Body:**
```
{
    user: {
        email: string,
    },
    mentor: {
        cohortYear: number,
        projectsIds?: number[],
    }
}
```

### Add a Mentor role to an existing account
POST: `/api/users/:userId/mentor`

**Request Body:**
```
{
    mentor: {
        cohortYear: number,
        projectsIds?: number[],
    }
}
```

### Creating multiple accounts with Mentor role
POST: `/api/users/create-mentor/batch`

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
            mentor: {
                cohortYear: number,
            }
        }
    ]
}
```
