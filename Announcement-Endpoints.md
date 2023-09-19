### Get all announcements
GET: `/api/announcements`
- Authorization Required: `authorizeTargetAudienceRole`

| Query Params | Description | Optional |
| -------- | -------- | --------|
|cohortYear|Cohort year of the projects|false|
|search|Search for announcements based on match with title and content|true|
|targetAudienceRole|Filter announcements based on the target audience role|true (If not specified, it will match all roles)|


**Response Body:**
```
{
    announcements: [
        {
	    id: number,
            createdAt: string,
            updatedAt: string,
            targetAudienceRole: string,
            title: string,
            content: string,
            author: User,
            cohortYear: number,
            _count: {
                announcementComments: number,
            },
            // Announcement read logs belonging to the user
            announcementReadLogs: [
                {
		    id: number,
                    createdAt: string,
		    updatedAt: string,
                }
            ],
	}
    ]
}
```

### Get a single announcement
GET: `/api/announcements/:announcementId`

- Authorization Required: `authorizeRoleForAnnouncement`

**Response Body:**
```
{
    announcement: {
        id: number,
        createdAt: string,
        updatedAt: string,
        targetAudienceRole: string,
        title: string,
        content: string,
        // 2d array of comments where each inner-array represents a thread of comments (same parent comment and arrange in ascending chronological order)
        announcementCommentThreads: [
            [
                {
                    id: number,
                    createdAt: string,
                    updatedAt: string,
                    content: string,
                    author: User,
		}
            ]
        ],
        author: User,
        cohortYear: number,
    }
}
```

### Create a new announcement
POST: `/api/announcements`
- Authorization Required: `authorizeAdmin`

**Request Body:**
```
{
    announcement: {
        targetAudienceRole: string,
        title: string,
        content: string,
        authorId: number,
        cohortYear: number,
        shouldSendEmail: boolean
    }
}
```

### Edit an existing announcement
PUT: `/api/announcements/:announcementId`
Authorization Required: `authorizeAdmin`

**Request Body:**
```
{
    announcement: {
        targetAudienceRole?: string,
        title?: string,
        content?: string,
    }
}
```

### Delete an existing announcement
DELETE: `/api/announcements/:announcementId`
Authorization Required: `authorizeAdmin`

### Create a new comment
POST: `/api/announcements/:announcementId/comments`

Authorization Required: `authorizeRoleForAnnouncement`

**Request Body:**
```
{
    comment: {
        content: string,
        authorId: number,
	parentCommentId?: number
    }
}
```

### Edit an existing comment
PUT: `/api/announcements/:announcementId/comments/:commentId`

Authorization Required: `authorizeAuthorOfComment`

**Request Body:**
```
{
    announcement: {
        content: string
    }
}
```

### Delete an existing comment
DELETE: `/api/announcements/:announcementId/comments/:commentId`

Authorization Required: `authorizeAuthorOfComment`

### Create a new log
POST: `/api/announcements/:announcementId/read`

Authorization Required: `authorizeRoleForAnnouncement`

###Get read percentage for an announcement
GET: `/api/announcements/:announcementId/read-percentage`

Authorization Required: `authorizeAdmin`

**Response Body:**
```
{
    readPercentage: {
        percentage: number,
        totalReadCount: number,
        totalUserCount: number
    }
}
```