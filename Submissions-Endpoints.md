### Get a submission via submission ID
GET: `/api/submissions/:submissionId`

**Response Body:**
```
{
    submission: {
        id: number;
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
    fromProjectId?: number;
    fromUserId?: number;
    toProjectId?: number;
    toUserId?: number;
}
```

**Response Body:**
```
{
    id: number;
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
    id: number;
    deadlineId: number;
    isDraft: true;
    answers: Answer[];
    fromProjectId?: number;
    fromUserId?: number;
    toProjectId?: number;
    toUserId?: number;
}
```