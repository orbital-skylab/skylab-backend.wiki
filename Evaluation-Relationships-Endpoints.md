### Create an Evaluation Relation

POST: `/api/relations`
- Authorization Required: `authorizeAdmin` OR `authorizeAdviserOfProject (of both fromProjectId and toProjectId)`

Request Body:

```
{
    relation: {
        fromProjectId: number;
        toProjectId: number;
    }
}
```

Response Body:

```
{
    relation: {
        id: number; // New Evaluation Relation ID
        fromProjectId: number;
        toProjectId: number;
        fromProject: Project;
        toProject: Project;
    }
}
```

### Create Many Evaluation Relations (via Group)

POST: `/api/relations/group`
- Authorization Required: `authorizeAdmin` OR `authorizeAdviserOfProject (of all projectIds)`


Request Body:
```
{
    projectIds: number[];
}
```

Response Body:
```
{
    message: string; // e.g. "12 was created successfully"
}
```


### Get Evaluation Relations (with Filter)
GET: `/api/relations`
- Authorization Required: `authorizeSignedIn`

| Query Param | description | Optional |
| -------- | -------- | -------- |
| from     | Project ID of the Project in the From field of the relation     | true     |
| to     | Project ID of the Project in the To field of the relation      | true     |

Response:

```
{
    fromProject?: Project; // included when query param "from" is provided
    toProject?: Project;   // included when query param "to" is provided
    relations: EvaluationRelation[]
}
```

##### Evaluation Relation Data:
```
{
    id: number;
    fromProjectId: number;
    toProjectId: number;
    fromProject?: Project; // included if no singular "from" was supplied
    toProject?: Project; // included if no singular "to" was supplied
    adviser: Adviser;
}
```

### Get Evaluation Relations under an Adviser
- Authorization Required: `authorizeSignedIn`

GET: `/api/relations/adviser/:adviserId`
| Query Param | description | Optional |
| -------- | -------- | -------- |
| adviserId     | Adviser ID of the projects to retrieve evaluation relations for    | false     |

Response Body:
```
{
    relations: EvaluationRelation[]
}
```

##### Evaluation Relation Data:
```
{
    id: number;
    fromProjectId: number;
    toProjectId: number;
}
```

### Delete Evaluation Relation by Relation ID

DELETE: `/api/relations/:relationId`
- Authorization Required: `authorizeAdmin` OR `authorizeAdviserOfRelation`

Response Body:
```
{
    relation: {
        id: number;
        fromProjectId: number;
        toProjectId: number;
    }
}
```

### Update Evaluation Relation by Relation ID
PUT: `/api/relations/:relationId`

Request Body:
```
{
    relation: {
        fromProjectId?: number;
        toProjectId?: number;
    }
}
```

Response Body:
```
{
    relation: {
        id: number;
        fromProjectId: number;
        toProjectId: number;
        fromProject: Project;
        toProject: Project;
    }
}
```

### Delete Evaluation Relations under an Adviser

DELETE: `/api/relations/adviser/:adviserId`
- Authorization Required: `authorizeAdmin`
- Currently unused

Response Body:
```
{
    relations: {
        count: number;
    }
}
```

### Delete Evaluation Relations of a Project

DELETE: `/api/relations/project/:projectId`
- Authorization Required: `authorizeAdmin` OR `authorizeAdviserOfProject`

Response Body:
```
{
    relations: {
        count: number;
    }
}
```