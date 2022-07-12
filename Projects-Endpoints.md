# Projects Endpoints

### Creating a project
POST: `/api/projects`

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
GET: `/api/students/:studentId/project`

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

### Get a all projects via adviser ID (Grouped by evaluation groups)
GET: `/api/advisers/:adviserId/projects`

**Response Body:**
```
{
    groups: [
        {
            groupId: number;
            projects: [
                {
                  id: number;
                  name: string;
                  students: Student[];
                  adviser: Adviser;
                  mentor?: Mentor;
                  achievement: LEVEL_OF_ACHIEVEMENT;
                  cohortYear: number;
                }
            ]
        }
    
    ]
}
```

### Get a all projects via mentor ID
GET: `/api/mentors/:mentorId/projects`

**Response Body:**
- *Refer to response boy of `/api/advisers/:adviserId/projects`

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