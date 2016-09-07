[Home](https://github.com/AleksNowicka/Java_zzjp_2016_rpg_creator/wiki)
***
Whole database consists of 3 tables:

1. Users
1. Characters
1. Groups

###1. User
Contains all users information. Columns:

1. id
1. nick
1. emailAddress
1. password
1. icon

###2. Characters
Contains information about all created characters, including reference to group they belong to. Columns:

1. id
1. name
1. gender
1. hair 
1. hat 
1. outfit 
1. eyes 
1. accessories 
1. belongsToGroup (id from Groups table)

###3. Groups
Contains information about all created groups. Columns:

1. id
1. name
1. description
1. maxGroupMembers
1. groupIcon
1. owner (id from User table)