Clicking on a user node will populate the **Node Info** tab with information about that user:

![BloodHound User Node Information](http://i.imgur.com/48mufLx.png)

-**Node**: This is the label for the node, and is in domain simple format.

-**SAMAccountName**: This is the SAMAccountName for the user. This information is not currently collected by the ingestor.

-**Display Name**: This is the Windows display name for the user. This information is not currently collected by the ingestor.

-**Password Last Changed**: This is the date for when the user's password last changed. This information is not currently collected by the ingestor.

-**First Degree Group Memberships**: These are the groups that the user is explicitly a member of. This is the information you would see when typing `net user username /domain`