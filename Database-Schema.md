Database SchemaTrellow Schema
Users have boards
Boards have lists 
Boards have members  
Lists have items
Items have comments
Items have descriptions

Users Table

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