### Get all cohorts
GET: `/api/cohorts`

### Get latest cohorts
GET: `/api/cohorts/latest`

### Create a new cohort
POST: `/api/cohorts`
- Authorization Required: `authorizeAdmin`

**Request Body:**
```
{
    cohort: {
        startDate: string,
        endDate: string,
        academicYear: number
    }
}
```

### Edit an existing cohort
PUT: `/api/cohorts/:cohortYear`
- Authorization Required: `authorizeAdmin`

**Request Body:**
```
{
    cohort: {
        startDate?: string,
        endDate?: string
    }
}
```

### Delete an existing cohort
DELETE: `api/cohorts/:cohortYear`
- Authorization Required: `authorizeAdmin`