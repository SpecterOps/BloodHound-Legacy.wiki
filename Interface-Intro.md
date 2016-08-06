#Using the Interface

The BloodHound interface is designed to be intuitive and operationally focused. Because BloodHound is compiled as an Electron app, it is platform independent and runs on Windows, OSX, and Linux.

When you first open BloodHound, you are greeted by the logon prompt:

![BloodHound logon prompt](http://i.imgur.com/QFH6wJH.png)

The "Database URL" is the IP address and port where your neo4j database is running, and should be formatted as http://<ip>:7474/

The **DB Username** is the username for the neo4j database. The default username for a neo4j database is **neo4j**.

The **DB Password** is the password for the neo4j database. The default password for a neo4j database is **neo4j**. The password for the provided example database is **BloodHound**.

Upon successful logon, BloodHound will draw any group(s) with the "Domain Admins" in their name, and show you the effective users that belong to the group(s).