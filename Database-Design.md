Skylab runs on a PostgreSQL Relational Database. If you are looking to modify the database design, do take some time to read this section in order to familiarize yourself with the current database schema.

---

#### Entity Relationship Diagram

![](https://github.com/orbital-skylab/skylab-backend/blob/staging/public/ER%20Diagram.drawio.svg)

#### Design Decisions

1. One-to-Many Relationship Between `User` and `Student`/`Mentor`/`Adviser`/`Administrator`

Due to the nature of Orbital, one `User` might have different roles depending on the `Cohort` that they are in. For example, while a `User` might have been a `Student` in the `Cohort` of 2022, they might come back as an `Adviser` in 2023. Hence, we enforced a One-to-Many relationship between `User` and the different roles available in Orbital.

2. Generalizing forms to the generic `Deadline`-`Question`-`Option` relationship.

One of the major improvements we were tasked to implement in Skylab v2 was the ability to create custom forms. To achieve this, we decided to merge the different forms required throughout the Orbital lifecycle (e.g. Milestone, Survey, Evaluation) into a generic `Deadline` entity. This not only allows administrators to create customized deadlines for each cohort, but they can also easily add or remove questions attached to each `Deadline` (similar to Google Forms)