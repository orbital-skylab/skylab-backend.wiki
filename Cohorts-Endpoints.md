### Get all cohorts

### Get latest cohorts

### Create a new cohort

### Edit an existing cohort
PUT: `/api/cohorts/:cohortYear`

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