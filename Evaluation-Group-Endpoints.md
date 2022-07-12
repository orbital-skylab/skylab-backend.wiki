### Get all evaluation groups with project data via Adviser ID
GET: `/api/groups/adviser/:adviserId`

**Response Body:**
```
{
    groups: [
        {
            groupId: number;
            projects: Project[];
        }
    ]
}
```

### Create an evaluation group
POST: `/api/groups`

**Request Body:**
```
{
    projects: number; // projectId
}
```

**Response Body:**
```
{
    groups: [
        {
            groupId: number;
            projects: Project[]
        }
    ]
}
```

### Edit an evaluation group
PUT: `/api/groups/:groupId`

**Request Body:**
```
{
    projects: number; // projectId
}
```

**Response Body:**
```
{
    groups: [
        {
            groupId: number;
            projects: Project[]
        }
    ]
}
```

### Delete an evaluation group
DELETE: `/api/groups/:groupId`

**Response Body:**
```
{
    message: string;
}
```