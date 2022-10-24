* in order to have a new drive base for certain users, you need a user group and gpo to handle it
* the group was already in place with Sales-Users so all that was required was a GPO
* https://learn.microsoft.com/en-us/answers/questions/129208/gpo-drive-mapping.html this link proved useful in navigating to the section I needed
* from there you can select the drive you want to be used by the file share, either being mapped automatically, or in this instance, being mapped to a selected letter (S:)
* form there confirm that the required both user group and computer group is on the GPO's settings, or you will have problems as it will not affect just the users since it is a drive setting