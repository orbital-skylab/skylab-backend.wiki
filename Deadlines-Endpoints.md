
### Creating a deadline
POST: `/api/deadlines`

**Request Body:**
```
{
    deadline: {
        cohortYear: number
        desc?: string
        name: string
        dueBy: dateTime
        type: enum
        evaluatingDeadlineId: number; // If type == "Evaluation", indicates the deadline that this evaluation is linked to (e.g. Milestone 1 Evaluation for Milestone 1)
    }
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
{
    deadlines: [
        {
            id: 1,
            cohortYear: 2022,
            name: "Milestone 1",
            desc: "This is the first Milestone",
            dueBy: "2022-06-18T02:42:34.564Z",
            type: "Milestone"
        }
    ]
]
```
### Reading a single deadline
GET: `/api/deadlines/:deadlineId`

**Sample Response:**

```
{
    id: 1,
    cohortYear: 2022,
    name: "Milestone 1",
    desc: "This is the first Milestone",
    dueBy: "2022-06-18T02:42:34.564Z",
    type: "Milestone"
}
```

### Updating a deadline
PUT: `/api/deadlines/:deadlineId`

**Request Body:**
```
{
    deadline: {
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
        id: 1,
        cohortYear: 2022,
        name: "Milestone 1",
        desc: "This is the first Milestone"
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

PUT: `/api/deadlines/:deadlineId/questions`

**Sample Request Body:**
- *(sections order is implied by index)*
- *(questions order is implied by index)*
- *(options order is implied by index)*
```
{
    sections: [
        {
            name: "Poster Evaluation",
            desc: "How good is this team's poster submission?"
            questions: [
                {
                    question: "How well did this team do?",
                    desc: "Rate the team based on ...",
                    type: "ShortAnswer"
                },
                {
                    question: "What would you rate this team?",
                    desc: "Please rate this team on ...",
                    type: "MultipleChoice",
                    options: [
                        "1 / 5 - Good enough for Vostok",
                        "2 / 5 - Good enough for enough for Gemini"
                    ]
                }
            ]
        }, 
        {
            name: "Video Evaluation",
            desc: "How good is this team's video submission?",
            questions: [
                {
                    question: "How well did this team do?",
                    desc: "Rate the team based on ...",
                    type: "ShortAnswer"
                },
                {
                    question: "What would you rate this team?",
                    desc: "Please rate this team on ...",
                    type: "MultipleChoice",
                    options: [
                        "1 / 5 - Good enough for Vostok",
                        "2 / 5 - Good enough for enough for Gemini"
                    ]
                }
            ]
        }
    
    ]
}
```

___