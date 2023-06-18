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
* more in the future

table channel: 
* id (primary key)
* user_1_id (foreign key)
* user_2_id (foreign key)


index message(channel_id)  
index channel(user_1_id)  
index channel(user_2_id)  
