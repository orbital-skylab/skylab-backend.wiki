# Auth Endpoints

### Check if authenticated
GET: `/api/auth/:userId/info`

- Gets roles based on the latest cohort year

**Sample Response Body:**
```
{
    user: {
        id: number;
        name: string;
        email: string;
        profilePicUrl?: string;
        githubUrl?: string;
        linkedinUrl?: string;
        personalSiteUrl?: string;
        selfIntro?: string;
        student?: {
            id: number
            cohortYear: number; 
            projectId: number;
            nusnetId: string;
            matricNo: string;
        },
        adviser?: {
            id: number
            cohortYear: number;
            projectIds: number[];
            nusnetId: string;
            matricNo: string;
        };
        mentor?: {
            id: number,
            cohortYear: number, 
            projectIds: number[], 
        },
        administrator?: {
            id: number,
            startDate: string,
            endDate: string,
        };
        facilitator?: {
            id: number,
            cohortYear: number
        },
    }
}
```

### Account Sign In
POST `/api/auth/sign-in`

**Request Body:**
```
{
    email: string,
    password: string,
}
```
**Response Body:**
- *Refer to response body of `/api/auth/info`*


### Account Sign Out
GET `/api/auth/:userId/sign-out`

- Signs user out and clears cookies