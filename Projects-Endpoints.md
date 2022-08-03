# Projects Endpoints

### Creating a project
POST: `/api/projects`
- Authorization Required: `authorizeAdmin`

**Sample Request Body:**
```
{
    "project": {
        name: "Test Project",
        achievement: "Vostok",
        cohortYear: 2022,
        students?: [23, 24],
        adviser?: 1,
        mentor?: 2,
    }
}
```

### Get a single project via student ID
GET: `/api/projects/student/:studentId`
- Currently unused

**Sample Response Body:**
```
{
  id: number;
  name: string;
  students: Student[];
  adviser: Adviser;
  mentor?: Mentor;
  achievement: "Apollo";
  cohortYear: 2022;
}
```

### Get all projects via adviser ID
GET: `/api/projects/adviser/:adviserId`

**Response Body:**
```
{
  projects: [
    id: number;
    name: string;
    proposalPdf: string;
    students: Student[];
    adviser: Adviser;
    mentor?: Mentor;
    achievement: LEVEL_OF_ACHIEVEMENT;
    cohortYear: number;
    groupId: number;
  ]
}
```

### Get all projects via mentor ID
GET: `/api/projects/mentor/:mentorId`

**Response Body:**
```
{
  projects: [
    id: number;
    name: string;
    proposalPdf: string;
    students: Student[];
    adviser: Adviser;
    mentor?: Mentor;
    achievement: LEVEL_OF_ACHIEVEMENT;
    cohortYear: number;
    groupId: number;
  ]
}
```

### Get all projects
GET: `/api/projects`

| Query Params | Description | Optional |
| -------- | -------- | -------- |
| cohortYear     | Cohort year of the projects      | false     |
| achievement     | Level of achievement of the projects      | true     |
| page     | Offset of the records to return (For pagination)     | true     |
| limit     | Limit of the records to return (For pagination)     | true     |
| search     | Query to search for projects via the project name, student names, adviser names, and mentor names      | true     |


**Response Body:**
- *Refer to response body of `/api/advisers/:adviserId/projects`*

### Get project ID and name by cohort
GET: `/api/projects/lean`

| Query Params | Description | Optional |
| -------- | -------- | -------- |
| cohortYear     | Cohort year of the projects      | false     |



**Response Body:**
```
[
    {
      id: number;
      name: string;
    }
]
```

### Editing a project
PUT: `/api/projects/:projectId`
- Authorization Required: `authorizeAdmin` OR `authorizeAdviserOfProject`

**Request Body:**
```
{
    name?: string,
    achievement?: LEVEL_OF_ACHIEVEMENT,
    proposalPdf?: string,
    students?: number[], // studentId
    adviser? number, // adviserId
    mentor?: number, // mentorId
}
```

**Sample Response Body:**
```
{
    id: number,
    name: string,
    proposalPdf: string,
    achievement: string,
    cohortYear: number,
    students?: Student[], (flattened)
    adviser? Adviser,
    mentor?: Mentor,
}
```