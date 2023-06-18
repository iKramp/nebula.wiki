Details about the database structure (work in progress):

table message:
* id (primary key)
* user_id (foreign key)
* text
* date created
* channel_id (foreign key)

table user:
* id (primary key)
* profile photo
* name (unique)
* DMs (foreign keys)
* more in the future

table channel: 
* id (primary key)
* latest_cluster (foreign key)
* date last_message


index message(channel_id)
