
# Student Dashboard

### Get deadlines via a student ID
GET: `/api/dashboard/student/:studentId/deadlines`

**Response Body:**
```
{
    deadlines: [
        {
            deadline: {
                name: string;
                id: number;
                type: DEADLINE_TYPES;
                dueBy: string; // ISO 8601
            },
            toProject?: { // Only applicable for type 'Evaluation' and 'Feedback'
                id: number;
                name: string;
                submissionId?: number; // Exists when project has made a submission for the specified deadline
            },
            toUser?: {// Only applicable for type 'Feedback'
                id: number;
                name: string;
            },
            submission?: { // Only exists if a draft OR a submission has been created
                id: number;
                updatedAt: string; // ISO 8601
                isDraft: boolean;
            }

            
        }
    ]
}
```

### Get peer milestone submissions via a student ID
GET: `/api/dashboard/student/:studentId/milestones`

**Response Body:**
```
{
    deadlines: [
        {
            deadline: {
                id: number;
                name: string;
                type: 'Milestone',
                dueBy: string; // ISO 8601
            },
            submissions: [
                {
                    submissionId: number,
                    fromProject: {
                        id: number;
                        name: string;
                    },
                    updatedAt: string; // ISO 8601
                }    
            ]
        }
    ]
}
```

### Get peer evaluations/feedback submissions via a student ID
GET: `/api/dashboard/student/:studentId/evaluations-feedbacks`

**Response Body:**
```
{
    deadlines: [
        {
            deadline: {
                id: number;
                name: string;
                type: 'Evaluation' | 'Feedback',
                dueBy: string; // ISO 8601
            },
            submissions: [
                {
                    submissionId: number,
                    fromProject?: { // Only applicable when deadline.type === 'Evaluation'
                        id: number;
                        name: string;
                    },
                    fromUser?: { // Only applicable when deadline.type === 'Evaluation' OR 'Feedback'
                        id: number;
                        name: string;
                    },
                    updatedAt: string; // ISO 8601
                }    
            ]
        }
    ]
}
```

# Adviser Dashboard

### Get deadlines via an adviser ID
GET: `/api/dashboard/adviser/:adviserId/deadlines`

**Response Body:**
```
{
    deadlines: [
        {
            deadline: {
                name: string;
                id: number;
                type: 'Evaluation';
                dueBy: string; // ISO 8601
            },
            toProject: {
                id: number;
                name: string;
            },
            submission?: { // Only exists if a draft OR a submission has been created
                id: number;
                updatedAt: string; // ISO 8601
            }
        }
    ]
}
```

### Get advisee submissions via an adviser ID
GET: `/api/dashboard/adviser/:adviserId/submissions`

**Response Body:**
```
{
    deadlines: [
        {
            deadline: {
                id: number;
                name: string;
                type: DEADLINE_TYPE,
                dueBy: string; // ISO 8601
            },
            submissions: [
                {
                    submissionId: number,
                    fromProject: {
                        id: number;
                        name: string;
                    },
                    toProject?: {  // Only applicable when deadline.type === 'Evaluation' OR 'Feedback'
                        id: number;
                        name: string;
                    },
                    toUser?: { // Only applicable when deadline.type === 'Feedback'
                        id: number;
                        name: string;
                    },
                    updatedAt: string; // ISO 8601
                }    
            ]
        }
    ]
}
```