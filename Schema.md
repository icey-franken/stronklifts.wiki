consider adding data model pictures from https://drawsql.app/app-academy-5/diagrams/stronklifts

# Users

| Column name | Data Type | Details |
|-|-|-|
| id | integer | not null, primary key |
| username | string | not null, [indexed], unique |
| email | string | not null, [indexed], unique | 
| ~~session_token~~ | string | not null, [indexed], unique |
| password_digest | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* additional info about data table
* what does it mean to say a thing is indexed? Justin has email username and session_token as indexed in details column


# [Table name]

| Column name | Data Type | Details |
|-|-|-|
| xxx | xxx | xxx |
| xxx | xxx | xxx | 
