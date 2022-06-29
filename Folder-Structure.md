If you are new to the repo, do take some time reading this section in order to familiarize yourself with the structure of the project as well as the responsibilities of each folder so that you can quickly learn how to navigate the codebase.

```
/skylab-backend
├── ./github
├── /prisma
│   ├── /migrations
│   └── schema.prisma
└── /src
    ├── /environments
    ├── /errors
    ├── /helpers
    ├── /models
    ├── /routes
    ├── /utils
    ├── index.ts
    └── server.ts
```

---

#### 1. `.github/`

- Contains `.yml` files that are responsible for configuring [GitHub actions](https://github.com/features/actions)
- These actions help to run automated checks such as linting, formatting and testing to ensure code quality and consistency

#### 2. `prisma/`

- Contains all the files necessary to initialize and utilize [Prisma](https://www.prisma.io/), the ORM connector between Express and the PostgreSQL Database
- The `/migrations` folder contains `.sql` files representing the migrations of the database as the schema changes
- The `prisma.schema` file contains the schema definition of the current PostgreSQL Database

#### 3. `src/`

- Contains the source code powering the Skylab Backend Server
- This directory is split into several subdirectories, with the main ones being `models`, `helpers`, and `routes`

##### 3.1 `src/models/`

- Contains methods that interface with the database directly
- This involves SQL queries available via the Prisma Client (e.g. `findMany`, `delete`, `update`)



