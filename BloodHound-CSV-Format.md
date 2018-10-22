### **NOTE: As of BloodHound 2.0, CSV files are not supported. The current version of SharpHound exports JSON files, not CSV files. See this page for more information on ingesting JSON files into the BloodHound database: [https://github.com/BloodHoundAD/BloodHound/wiki/JSON-Ingestion](https://github.com/BloodHoundAD/BloodHound/wiki/JSON-Ingestion)**

If the results from **Get-BloodHoundData** are exported to CSV files with **Export-BloodHoundCSV**, the custom PSObjects returned are correlated and four separate CSV file types/formats are written to disk.

### user_sessions.csv

This file preserves the information needed to specify which users are logged on where. It is fed by Get-NetSession/Get-NetLoggedOn/Invoke-UserHunter results. The weight attribute indicates the confidence in the relationship.

```
UserName,ComputerName,Weight
"john@domain.local","computer2.domain.local",1
```

### group_memberships.csv

This file preserves the information needed to specify which groups/users are a member of which groups in a domain. It is fed by Get-NetGroupMember.

```
AccountName,AccountType,GroupName
"john@domain.local","user","GROUP1"
"computer3.testlab.local","computer","GROUP1"
```

### local_admins.csv

This file preserves the information needed to specify which users/groups have local administrator rights on which systems in the domain. It is fed by Get-NetLocalGroup.

```
AccountName,AccountType,ComputerName
"john@domain.local","user","computer2.domain.local"
```

### acls.csv

This file contains abusable ACEs against user and group objects in the domain.

```
"ObjectName","ObjectType","PrincipalName","PrincipalType","ActiveDirectoryRights","ACEType","AccessControlType","IsInherited"
```

### trusts.csv

This file preserves the information needed to specify the domain trusts that are reachable.

```
SourceDomain,TargetDomain,TrustDirection,TrustType,Transitive
"domain.local","dev.domain.local","Bidirectional","ParentChild","True"
```

