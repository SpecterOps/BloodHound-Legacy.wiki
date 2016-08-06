#Using the Interface

The BloodHound interface is designed to be intuitive and operationally focused. Because BloodHound is compiled as an Electron app, it is platform independent and runs on Windows, OSX, and Linux.

#Authentication

When you first open BloodHound, you are greeted by the logon prompt:

![BloodHound logon prompt](http://i.imgur.com/QFH6wJH.png)

The "Database URL" is the IP address and port where your neo4j database is running, and should be formatted as http://<ip>:7474/

The **DB Username** is the username for the neo4j database. The default username for a neo4j database is **neo4j**.

The **DB Password** is the password for the neo4j database. The default password for a neo4j database is **neo4j**. The password for the provided example database is **BloodHound**.

#Overview

Upon successful logon, BloodHound will draw any group(s) with the "Domain Admins" in their name, and show you the effective users that belong to the group(s):

![BloodHound interface overview](http://i.imgur.com/GMububf.png)

Above, the BloodHound interface is split into 5 parts:

1. Menu and search bar
2. Graph drawing area
3. Settings
4. Zoom in/out and reset
5. Raw cypher query

#Menu and search bar



#Graph drawing area

This is the area where BloodHound will draw nodes and edges. Hitting **ctrl** will cycle though three options for displaying node labels: Default Threshold, Always Show, Never Show. You may click and hold a node to drag it to a different spot. You may also click a node, and BloodHound will populate the node info tab with information about that node.

#Settings

![Settings](http://i.imgur.com/ltb5p1k.png)

1. Refresh - BloodHound will re-calculate and re-draw the current display.
2. Export Graph - BloodHound can export the currently drawn graph to JSON format, or as a a PNG.
3. Import Graph - BloodHound will draw an imported graph in JSON format.
4. Upload Data - BloodHound will automatically detect and then ingest CSV formatted data. For more information on this, see [CSV ingestion](https://github.com/adaptivethreat/Bloodhound/wiki/CSV-Ingestion).

#Zoom in/out and reset

The plus sign (*+*) will zoom in. The minus sign (*-*) will zoom out. The center icon will reset the graph to the default zoom.

#Raw cypher query

BloodHound allows you to run custom cypher queries against the currently loaded neo4j database. For more information on this topic, see [Cypher query language](https://github.com/adaptivethreat/Bloodhound/wiki/Cypher-Query-Language).