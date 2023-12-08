### Get Latest Application Form 
GET: `/api/application/`

- Authorization Required: `authorizeNotSignedIn`

**Response Body:**
```
{
    deadline: {
	    id: number,
        name: string,
        cohortYear: number,
        createdOn: Date,
        dueBy: Date,
        desc: string | null,
        type: DeadlineType,
        updatedAt: Date,
        evaluatingMilestoneId: number | null,
        evaluating: Deadline | null,
    },
    sections: [
        {
            id: number,
            name: string,
            desc: string | null,
            sectionNumber: number,
            deadlineId: number,
            questions: {
                options: string[] | undefined,
                id: number,
                questionNumber: number,
                question: string,
                desc: string,
                type: QuestionType,
                isAnonymous: boolean,
                sectionId: number
            }
        }
    ]
}
```

### Get All Submissions for Latest Application 
GET: `/api/application/submissions`

- Authorization Required: `authorizeAdmin`

| Query Params | Description | Optional |
| -------- | -------- | --------|
|limit|Cursor limit|true|
|page|Cursor page|true|
|search|Text-based input that matches against team name|true|
|achievement|Level of achievement  of application|true|
|status|Status of application|true


**Response Body:**
```
{
    applications: [
        {
	    submissionId: number,
            teamName: string,
            achievement: AchievementLevel,
            status: ApplicationStatus
        }
    ]
}
```

### Submit an Application 
POST: `/api/application/`

- Authorization Required: `authorizeNotSignedIn`

**Response Body:**
```
{
    application: {
        answers: Answer[],
        id: number,
        isDraft: boolean,
        updatedAt: Date,
        fromUserId: number | null,
        toUserId: number | null,
        fromProjectId: number | null,
        toProjectId: number | null,
        deadlineId: number
    }
}
```

### Reject an Application 
PUT: `/api/application/reject/:applicationSubmissionId`
- Authorization Required: `authorizeAdmin`

**Response Body:**
```
{
    application: {
	    submissionId: number,
            teamName: string,
            achievement: AchievementLevel,
            status: ApplicationStatus
    }
}
```

### Approve an Application 
PUT: `/api/application/approve/:applicationSubmissionId`
- Authorization Required: `authorizeAdmin`

**Response Body:**
```
{
    application: {
	    submissionId: number,
            teamName: string,
            achievement: AchievementLevel,
            status: ApplicationStatus
    }
}
```

### Withdraw an Application 
DELETE: `/api/application/:applicationSubmissionId`

- Authorization Required: `authorizeAdmin`

**Response Body:**
```
{
    application: {
	    submissionId: number,
            teamName: string,
            achievement: AchievementLevel,
            status: ApplicationStatus
    }
}
```