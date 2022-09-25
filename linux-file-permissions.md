* to create a group you can use the groupadd command, followed by the name of the group
* to add a user to a group you can use the usermod command with the -aG (append group) option, then all you have to do is follow it with the user your desire to add to the group
to change the group on a file or directory you can use the chgrp command, followed by the group then the directory/file (e.x. chgrp management /Management)
* chmod changes permissions on a file or directory, u is user, g is group and o is other (e.x. chmod g+rwx)
* chmod can also be used with a triple octet string (e.x. 777 is rwx for everyone) r = 4, w = 2 and x = 1, so making a file read write only for everyone except the other group would be 660