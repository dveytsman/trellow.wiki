# Database Schema
## Trellow Schema
## Users Table

 column name | data | details
|---|---|---|
ID | integer | not null, primary key
Username | string | not null | indexed
Password digest | string | not null 
Session Token | string | not null, indexed, unique
created_at | datetime | not null
update_at | datetime | not null

## Board Table
column name | data | details
|---|---|---|
ID | integer | not null, primary key
creator_id | integer | not null, foreign key
list_id | integer | not null, foreign key

List Table

column name | data | details
|---|---|---|
ID | integer | not null, primary key
board_id | integer | not null, foreign key

Connections table

 column name | data | details
|---|---|---|
ID | integer | not null, primary key
board_id | integer | not null, foreign key
creator_id | integer | not null, foreign key
member_id | integer | not null, foreign key