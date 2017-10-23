# Database Schema
## Trellow Schema
##Users Table
 column name | data | details
|---|---|---|

ID | integer | not null, primary key
Username | string | not null | indexed
Password digest | string | not null 
Session Token | string | not null, indexed, unique
created_at | datetime | not null
update_at | datetime | not null




ID 
Username 
Password digest

Board Table
Id
creator_id
list_id

List Table

Id
board_id
creator_id


Connections table
id
board_id
creator_id
member_id