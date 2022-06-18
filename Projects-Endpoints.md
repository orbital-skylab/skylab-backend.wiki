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
  posterUrl: string;
  students: Student[];
  adviser: Adviser;
  mentor?: Mentor;
  achievement: "Apollo";
  cohortYear: 2022;
}
```

### Get a all projects via adviser ID
GET: `/api/advisers/:adviserId/projects`

### Get a all projects via mentor ID
GET: `/api/mentors/:mentorId/projects`

### Get all projects

### Adding users to a project
PUT: `/api/projects/users`

**Request Body:**
```
{
    projectID: number,
    students?: number[], // studentId
    adviser? number, // adviserId
    mentor?: number, // mentorId
}
```

**Sample Request Body:**
```
{
    projectID: 1,
    students?: [23, 24],
    adviser? 1,
    mentor?: null,
}
```
