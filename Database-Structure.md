[Home](https://github.com/AleksNowicka/Java_zzjp_2016_rpg_creator/wiki)
***
Whole database consists of 4 tables:

1. User
1. Characters
1. Groups
1. VisualElements

###1. User
Contains all users information. Columns:

1. id
1. nick
1. emailAddress
1. password

###2. Characters
Contains information about all created characters, including reference to group they belong to. Columns:

1. id
1. name
1. gender
1. hair (id from VisualElements table)
1. hat (id from VisualElements table)
1. outfit (id from VisualElements table)
1. eyes (id from VisualElements table)
1. accessories (id from VisualElements table)
1. belongsToGroup (id from Groups table)

###3. Groups
Contains information about all created groups. Columns:

1. id
1. name
1. description
1. maxGroupMembers
1. groupIcon (path to an image)
1. owner (id from User table)

###4. VisualElements
Contains information about paths to particular images used for character looks creation. Columns:

1. id
1. image (path to an image)