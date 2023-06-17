Details about the database structure (work in progress):

table message:
* id (primary key)
* user_id (foreign key)
* text
* date created

table user:
* id (primary key)
* profile photo
* name (unique)
* DMs (foreign keys)
* more in the future

table DM: 
* id (primary key)
* latest_cluster (foreign key)

table cluster //clusters follow a double linked list logic. the client stores the cluster id and sends it to the server when requesting new messages
              //they are used to group messages into managable and sortable chunks. maybe not needed if there's a nicer way but idk enough postgres yet. can be changed
* id (primary key)
* next_cluster (foreign key)
* previous_cluster (foreign key)
* messages (1000 unique foreign keys?)
