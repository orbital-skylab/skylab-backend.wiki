# Auth Endpoints

### Check if authenticated
GET: `/api/auth/info`

**Sample Response Body:**
```
{
    user: {
            
    }
}
```

### User Sign In
POST `/api/auth/sign-in`

**Request Body:**
```

```

### User Sign Out
POST `/api/auth/sign-out`

**Request Body:**
```

```

___

# Users Endpoints

### Get all students
GET: `/api/students`

### Get single student by email
GET `/api/students/:email`


### Creating a student
POST: `/api/students`

**Sample Request Body:**
```
{
    "user": {
        "email": "testNewStudent2@email.com",
        "matricNo": "A0214630J",
        "nusnetId": "e0530208",
        "cohortYear": 2022,
        "password"?: abcdef12345
    }
}
```

### Creating multiple students
POST: `/api/students/batch`

**Request Body:**
```
{
    "count": number
    "users": Array<{
        "email": string,
        "matricNo": string,
        "nusnetId": string,
        "cohortYear": number,
        "password"?: string
    }>
}
```

### Get all mentors
GET: `/api/mentors`

### Creating a mentor
POST: `/api/mentors`

**Request Body:**
```
{
    "user": {
        "email": string,
        "cohortYear": number,
        "password"?: string
    }
}
```

### Get all advisers
GET: `/api/advisers`

### Creating an adviser
POST: `/api/advisers`

**Request Body:**
```
{
    "user": {
        "email": string,
        "cohortYear": number,
        "password"?: string
    }
}
```

### Get all facilitators
GET: `/api/facilitators`

### Creating a facilitator
POST: `/api/facilitators`

**Request Body:**
```
{
    "user": {
        "email": string,
        "cohortYear": number,
        "password"?: string
    }
}
```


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

### Get a all projects via adviser ID
GET: `/api/advisers/:adviserId/projects`

### Get a all projects via mentor ID
GET: `/api/mentors/:mentorId/projects`

### Get all projects

### Adding users to a project
PUT: `/api/projects/users`

**Sample Request Body:**
```
    projectID: "1",
    students?: [23, 24],
    adviser? 1,
    mentor?: null,
```

# Deadlines Endpoints
### Creating a deadline
POST: `/api/deadlines`

**Request Body:**
```
{
 deadlines: {
   cohortYear: number
   name: string
   dueBy: dateTime
   type: enum
 }
```
### Reading deadlines
GET: `/api/deadlines`



| Query Param | Description | Optional |
| -------- | -------- | -------- |
| cohortYear|Cohort year of the deadline| true|
| name|Name of the deadline to do string matching|true|


**Sample Response:**
```
[
    {
        deadlineId: 1,
        cohortYear: 2022,
        name: "Milestone 1",
        dueBy: "2022-06-18T02:42:34.564Z",
        type: "Milestone"
    }
]
```
### Reading a single deadline
GET: `/api/deadlines/:deadlineId`

**Sample Response:**

```
{
    deadlineId: 1,
    cohortYear: 2022,
    name: "Milestone 1",
    dueBy: "2022-06-18T02:42:34.564Z",
    type: "Milestone"
}
```

### Updating a deadline
PUT: `/api/deadlines/:deadlineId`

**Request Body:**
```
{
 deadlines: {
   name?: string
   dueBy?: dateTime
   type?: enum
 }
}
```

### Deleting a deadline
DELETE: `/api/deadlines/:deadlineId`

### Reading all questions attached to a deadline

GET: `/api/deadlines/:deadlineId/questions`

**Sample Response:**
```
{
    deadline: {
        deadlineId: 1,
        cohortYear: 2022,
        name: "Milestone 1",
        dueBy: "2022-06-18T02:42:34.564Z",
        type: "Milestone"
    },
    questions: [
        {
            id: 1,
            deadlineId: 1,
            questionNumber: 1,
            question: "How well did this team do?",
            desc: "Rate the team based on the quality of their README, Poster, Video, Log and Technical proof of Concept.",
            type: "ShortAnswer"
        },
        {
            id: 2,
            deadlineId: 1,
            questionNumber: 2,
            question: "What would you rate this team?",
            desc: "Please rate this team on which level of achievement the quality of their work falls under.",
            type: "MultipleChoice",
            options: [
                "1 / 5 - Definitely good enough for Vostok",
                "2 / 5 - Definitely good enough for enough for Gemini",
            ]
        }
    ],
}

```
### Replace all questions attached to a deadline

POST: `/api/deadlines/:deadlineId/questions`

**Sample Request Body:**
- *(options order is implied by index)*
```
{
    questions: [
        {
            questionNumber: 1,
            question: "How well did this team do?",
            desc: "Rate the team based on the quality of their README, Poster, Video, Log and Technical proof of Concept.",
            type: "ShortAnswer"
        },
        {
            questionNumber: 2,
            question: "What would you rate this team?",
            desc: "Please rate this team on which level of achievement the quality of their work falls under.",
            type: "MultipleChoice",
            options: [
                "1 / 5 - Definitely good enough for Vostok",
                "2 / 5 - Definitely good enough for enough for Gemini"
            ]
        }
    ]
}

```

___

# Submissions Endpoints

### Upsert (update or create if it does not exist) a submission

POST: `/api/deadlines/:deadlineId/submissions`

**Sample Request Body:**
```
{
    submission: {
        submitter: evaluatorId,
        evaluatee?: evaluateeId, // TODO
    },
    answers: [
        {
            questionId: 1,
            answer: "This team did pretty well"
        },
        {
            questionId: 2,
            answer: "2 / 5 - Definitely good enough for enough for Gemini",
        },
        // Multiple choice
        {
            questionId: 3,
            answer: "Project Log is present",
        },
        {
            questionId: 3,
            answer: "README is present"
        }
    ]
}

```