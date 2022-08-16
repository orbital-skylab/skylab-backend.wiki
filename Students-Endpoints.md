### Get all students
GET: `/api/students`
- Authorization Required: `authorizeAdmin`
- Currently unused

| Query Params | Description | Optional |
| -------- | -------- | --------|
|cohortYear|Cohort year of the students|true|
|page|Page number to retrieve|true|
|limit|Number of records to retrieve|true|

**Response Body:**
```
{
    students: [
        {
            id: number;
            name: string;
            email: string;
            profilePicUrl?: string;
            githubUrl?: string;
            linkedinUrl?: string;
            personalSiteUrl?: string;
            selfIntro?: string;
            studentId: number;
            cohortYear: number;
            projectId: number;
            nusnetId: string;
            matricNo: string;
        }
    ]
}
```

### Get a single student
GET `/api/students/:studentId`
- Authorization Required: `authorizeAdmin`
- Currently unused

| Request Params | Description |
| -------- | -------- | 
|studentID|ID of Student in the Student table|

**Response Body:**
```
{
    student: {
        id: number;
        name: string;
        email: string;
        profilePicUrl?: string;
        githubUrl?: string;
        linkedinUrl?: string;
        personalSiteUrl?: string;
        selfIntro?: string;
        studentId: number;
        cohortYear: number;
        projectId: number;
        nusnetId: string;
        matricNo: string;
    }
}
```

### Edit a Student
PUT: `/api/students/:studentId`
- Authorization Required: `authorizeAdmin`

| Request Params | Description |
| -------- | -------- | 
|studentId|ID of Student in the Student table|

**Request Body:**
```
{
    student: {
        matricNo?: string
        nusnetId?: string,    
    }
}
```

### Creating a new User with the Student Role
POST: `/api/students`
- Authorization Required: `authorizeAdmin`

**Request Body:**
```
{
    user: {
        email: string,
        name: string,
        password?: string,
    },
    student: {
        matricNo: string,
        nusnetId: string,
        cohortYear: number,
        projectId: number?,
    }
}
```

### Creating Multiple Users with the Student Role
POST: `/api/students/batch`
- Authorization Required: `authorizeAdmin`

**Request Body:**
```
{
    count: number,
    projects: [
        {
            name: string,
            achievement: string,
            cohortYear: number,
            proposalPdf: string,
            students: [
                {
                    user: {
                        name: string,
                        email: string,
                    },
                    student: {
                        matricNo: string,
                        nusnetId: string,
                        cohortYear: number,
                    }
                },
                {
                    user: {
                        name: string,
                        email: string,
                    },
                    student: {
                        matricNo: string,
                        nusnetId: string,
                        cohortYear: number,
                    }
                }
            ]
        }    
    ]
}
```

### Add a Student role to an existing account
POST: `/api/users/:userId/student`
- Authorization Required: `authorizeAdmin`

**Request Body:**
```
{
    student: {
        matricNo: string
        nusnetId: string,
        cohortYear: number,    
        projectId: number,   
    }
}
```


