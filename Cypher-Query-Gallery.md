# This wiki is deprecated and will be removed on May 29th. For the most up-to-date documentation, see the [BloodHound ReadTheDocs.](https://bloodhound.readthedocs.io/en/latest/index.html)

Looking for more help with cypher? Join #cypher_queries in the [BloodHound Slack](https://bloodhoundgang.herokuapp.com/).

# Basic
Find all Windows 7 computers

    MATCH (c:Computer)
    WHERE toUpper(c.operatingsystem) CONTAINS "WINDOWS 7"
    RETURN c

Find every user object where the "userpassword" attribute is populated. _Neo4j web console only._

    MATCH (u:User)
    WHERE NOT u.userpassword IS null
    RETURN u.name,u.userpassword

Find every user that doesn't require kerberos pre-authentication. _Neo4j web console only._

    MATCH (u:User {dontreqpreauth: true})
    RETURN u.name

Return any group where the name of the group contains the string "SQL" followed by the string "ADMIN". This will match "SQL ADMINS" and will also match "SQL 2017 ADMINS". _Neo4j web console only._

    MATCH (g:Group)
    WHERE g.name =~ '(?i).*SQL.*ADMIN.*'
    RETURN g.name

Find every OU that contains the string "CITRIX".

    MATCH (o:OU)
    WHERE o.name =~ "(?i).*CITRIX.*"
    RETURN o

# Intermediate

Find all computers with sessions from users of a different domain (Looking for cross-domain compromise opportunities). _Neo4j web console only._

    MATCH (c:Computer)-[:HasSession]->(u:User {domain:'FOO.BAR.COM'})
    WHERE NOT c.domain = u.domain
    RETURN u.name,COUNT(c)

Find all users trusted to perform constrained delegation, return in order of the number of target computers. _Neo4j web console only._
 
    MATCH (u:User)-[:AllowedToDelegate]->(c:Computer)
    RETURN u.name,COUNT(c)
    ORDER BY COUNT(c) DESC

Return each OU in the database in order of the number of computers in that OU. _Neo4j web console only._

    MATCH (o:OU)-[:Contains]->(c:Computer)
    RETURN o.name,o.guid,COUNT(c)
    ORDER BY COUNT(c) DESC

Return the name of every computer in the database where at least one SPN for the computer contains the string "MSSQL". _Neo4j web console only._

    MATCH (c:Computer)
    WHERE ANY (x IN c.serviceprincipalnames WHERE toUpper(x) CONTAINS "MSSQL")
    RETURN c.name,c.serviceprincipalnames
    ORDER BY c.name ASC

Find groups with both users and computers that belong to the group. _Neo4j web console only._

    MATCH (c:Computer)-[r:MemberOf*1..]->(groupsWithComps:Group)
    WITH groupsWithComps
    MATCH (u:User)-[r:MemberOf*1..]->(groupsWithComps)
    RETURN DISTINCT(groupsWithComps) as groupsWithCompsAndUsers

Return each OU in the database that contains a Windows Server computer. Return rows where the columns are the name of the OU, the name of the computer, and the operating system of the computer. _Neo4j web console only._

    MATCH (o:OU)-[:Contains]->(c:Computer)
    WHERE toUpper(o.name) STARTS WITH "WINDOWS SERVER"
    RETURN o.name,c.name,c.operatingsystem

# Advanced
Find users who are not marked as "Sensitive and Cannot Be Delegated" that have Administrative access to a computer, and where those users have sessions on servers with Unconstrained Delegation enabled. _Neo4j web console only._ Author: [@NotMedic](https://twitter.com/NotMedic)

    MATCH (u:User {sensitive:false})-[:MemberOf*1..]->(:Group)-[:AdminTo]->(c1:Computer)
    WITH u,c1
    MATCH (c2:Computer {unconstraineddelegation:true})-[:HasSession]->(u)
    RETURN u.name AS user,c1.name AS AdminTo,c2.name AS TicketLocation
    ORDER BY user ASC

Find any computer that is NOT a domain controller that is trusted to perform unconstrained delegation. _Neo4j web console only._

    MATCH (c1:Computer)-[:MemberOf*1..]->(g:Group)
    WHERE g.objectsid ENDS WITH "-516"
    WITH COLLECT(c1.name) AS domainControllers
    MATCH (c2:Computer {unconstraineddelegation:true})
    WHERE NOT c2.name IN domainControllers
    RETURN c2.name,c2.operatingsystem
    ORDER BY c2.name ASC

Find every instance of a computer account having local admin rights on other computers. Return in descending order of the number of computers the computer account has local admin rights on. _Neo4j web console only._

    MATCH (c1:Computer)
    OPTIONAL MATCH (c1)-[:AdminTo]->(c2:Computer)
    OPTIONAL MATCH (c1)-[:MemberOf*1..]->(:Group)-[:AdminTo]->(c3:Computer)
    WITH COLLECT(c2) + COLLECT(c3) AS tempVar,c1
    UNWIND tempVar AS computers
    RETURN c1.name,COUNT(DISTINCT(computers))
    ORDER BY COUNT(DISTINCT(computers)) DESC