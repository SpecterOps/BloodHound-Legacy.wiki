# This wiki is deprecated and will be removed on May 29th. For the most up-to-date documentation, see the [BloodHound ReadTheDocs.](https://bloodhound.readthedocs.io/en/latest/index.html)

Pathfinding in BloodHound works similarly to how it works in your favorite maps software. Click on the road icon, and the 'Target Node' text box will pop down.

![BloodHound Pathfinding](pathfinding.png)

First, specify a 'Start Node'. This can be a any type of node in the BloodHound graph. BloodHound will autocomplete this field for you.

Next, specify a 'Target Node'. Again, this can be any type of node in the BloodHound graph, and BloodHound will autocomplete this field for you.

Press the 'Play' button, and BloodHound will determine all of the shortest paths between your start node and the target node, **if such paths exist**. Then, BloodHound will display the path(s) in the graph drawing area.