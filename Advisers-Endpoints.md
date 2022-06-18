### Get all advisers
GET: `/api/advisers`

| Query Params | Description | Optional |
| -------- | -------- | --------|
|cohortYear|Cohort year of the advisers|true|


**Response Body:**
```
{
    advisers: [
        {
            id: number;
            name: string;
            email: string;
            profilePicUrl?: string;
            githubUrl?: string;
            linkedinUrl?: string;
            personalSiteUrl?: string;
            selfIntro?: string;
            adviserId: number;
            cohortYear: number;
            projectIds: number[];
        }
    ]
}
```

### Get a single adviser

**Response Body:**
```
{
    adviser: {
        id: number;
        name: string;
        email: string;
        profilePicUrl?: string;
        githubUrl?: string;
        linkedinUrl?: string;
        personalSiteUrl?: string;
        selfIntro?: string;
        adviserId: number;
        cohortYear: number;
        projectIds: number[];
    }
}
```

### Create a new account with adviser role
POST: `/api/users/create-adviser`

**Request Body:**
```
{
    user: {
        email: string,
        password?: string
    },
    adviser: {
        cohortYear: number,
        projectsIds?: number[],
    }
}
```