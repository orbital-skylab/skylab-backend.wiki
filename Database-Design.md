Skylab runs on a PostgreSQL Relational Database. If you are looking to modify the database design, do take some time to read this section in order to familiarize yourself with the current database schema.

---

#### Entity Relationship Diagram

![](https://github.com/orbital-skylab/skylab-backend/blob/staging/public/ER%20Diagram.drawio.svg)

#### Design Decisions

1. One-to-Many Relationship Between `User` and `Student`/`Mentor`/`Adviser`/`Administrator`

Due to the nature of Orbital, one `User` might have different roles depending on the `Cohort` that they are in. For example, while a `User` might have been a `Student` in the `Cohort` of 2022, they might come back as an `Adviser` in 2023. Hence, we enforced a One-to-Many relationship between `User` and the different roles available in Orbital.

2. Generalizing forms to the generic `Deadline`-`Question`-`Option` relationship.

One of the major improvements we were tasked to implement in Skylab v2 was the ability to create custom forms. To achieve this, we decided to merge the different forms required throughout the Orbital lifecycle (e.g. Milestone, Survey, Evaluation) into a generic `Deadline` entity. This not only allows administrators to create customized deadlines for each cohort, but they can also easily add or remove questions attached to each `Deadline` (similar to Google Forms)

## Announcements database design

The following is the database diagram based on the `Announcements` feature. There are 3 new tables introduced: `Announcement`, `AnnouncementComment`, and `AnnouncementReadLog`

<img width="563" alt="image" src="https://github.com/orbital-skylab/skylab-backend/assets/63008910/b1a7f55b-8d06-4210-a5ed-e7cb643fcff1">

## Vote events database design

A `VoteEvent` has 3 related tables, `VoterManagement`, `VoteConfig`, and `ResultsFilter`

<img width="850" alt="image" src="https://github.com/user-attachments/assets/b35f2e62-9be9-4d9f-8cee-1af1f2222289">
