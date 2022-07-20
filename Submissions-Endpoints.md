### Get a submission via submission ID
GET: `/api/submissions/:submissionId`

**Response Body:**
```
{
    submissionId: number;
    deadlineId: number;
    isDraft: true;
    answers: Answer[];
    fromProjectId?: number;
    fromUserId?: number;
    toProjectId?: number;
    toUserId?: number;
}
```

**Suggested Response Body by Rayner:**
```
{
    submission: {
        submissionId: number;
        deadline: Deadline;
        sections: Section[];
        isDraft: true;
        answers: Answer[];
        fromProject?: Project;
        fromUser?: User;
        toProject?: Project;
        toUser?: User;
    }
}
```

### Create a new submission
POST: `/api/submissions/`

**Request Body:**
```
{
    deadlineId: number;
    answers: Answer[];
    fromProjectId?: number;
    fromUserId?: number;
    toProjectId?: number;
    toUserId?: number;
}
```

**Response Body:**
```
{
    submissionId: number;
    deadlineId: number;
    isDraft: true;
    answers: Answer[];
    fromProjectId?: number;
    fromUserId?: number;
    toProjectId?: number;
    toUserId?: number;
}
```

### Update a submission
PUT: `/api/submissions/:submissionId`

**Request Body:**
```
{
    answers: Answer[];
    isDraft: boolean;
}
```

**Response Body:**
```
{
    submissionId: number;
    deadlineId: number;
    isDraft: true;
    answers: Answer[];
    fromProjectId?: number;
    fromUserId?: number;
    toProjectId?: number;
    toUserId?: number;
}
```