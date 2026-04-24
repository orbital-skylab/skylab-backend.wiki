### Get a submission via submission ID
GET: `/api/submissions/:submissionId`
- Authorization Required: `authorizeSubmitter`

**Response Body:**
```
{
    submission: {
        id: number;
        deadline: Deadline;
        deadlineId: number;
        sections: Section[];
        isDraft: true;
        answers: Answer[];
        fromProject?: Project;
        fromProjectId?: number;
        fromUser?: User;
        fromUserId?: number;
        toProject?: Project;
        toProjectId?: number;
        toUser?: User;
        toUserId?: number;
        updatedAt: DateTime;
    }
}
```

### Create a new submission
POST: `/api/submissions/`
- Authorization Required: `authorizeSignedIn`

**Request Body:**
```
{
    deadlineId: number;
    fromProjectId?: number;
    fromUserId?: number;
    toProjectId?: number;
    toUserId?: number;
    answers?: Answer[] (without submission id)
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
- Authorization Required: `authorizeSubmitter`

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

### Get Anonymous Questions via Student ID
GET: `/api/submissions/student/:studentId/anonymous-questions`
- Authorization Required: `authorizeSignedIn`

Response Body:
```
{
    deadlines: [
        {
            deadline: Deadline,
            submissions: [
                {
                    sections: Section[],
                    answers: Answer[]
                }
            ]
        }
    ]
}
```

### Get Anonymous Questions via Adviser ID
GET: `/api/submissions/adviser/:adviserId/anonymous-questions`
- Authorization Required: authorizeSignedIn

**Response Body: **
```
{
    deadlines: [
        {
            deadline: Deadline,
            submissions: [
                {
                    sections: Section[],
                    answers: Answer[]
                }
            ]
        }
    ]
}
```

### Verify a Google Drive file against URL validation rules
POST: `/api/submissions/verify-drive-file`
- Authorization Required: `authorizeSignedIn`

**Request Body: **
```
{
    "url": "string",
    "questionId": "number | string",
    "urlType": "Generic | Image | Video",
    "urlValidationRules": {
        "maxFileSizeBytes": 10485760,
        "allowedPaperFormats": ["A1", "A4"],
        "minDurationSeconds": 30,
        "maxDurationSeconds": 180
    }
}
```
Notes:
* `url` is required
* `questionId` is optional
* if `questionId` is provided, the backend resolves `urlType` and `urlValidationRules` from the question record
* `urlType` and `urlValidationRules` may be omitted if `questionId` is supplied

**Response Body: **
```
{
    "verified": true,
    "message": "File verified successfully",
    "fileId": "string",
    "file": {
        "name": "string",
        "mimeType": "string",
        "size": 2048,
        "canDownload": true,
        "imageMetadata": {
            "width": 1754,
            "height": 1240,
            "rotation": 0
        },
        "videoMetadata": {
            "width": 1920,
            "height": 1080,
            "durationMillis": 120000
        }
    },
    "validation": {
        "isValid": true,
        "errors": []
    }
}
```

Possible failure cases include:
- invalid or incomplete Google Drive link
- file not accessible
- file cannot be downloaded for validation
- file does not satisfy the provided validation rules
- Google Drive temporarily blocks automated validation requests