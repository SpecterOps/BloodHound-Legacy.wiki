## PowerShell Ingestor

The PowerShell ingestor is at the heart of data collection for BloodHound. Like all PowerShell scripts, it must be run in a PowerShell runspace without execution policy restrictions. For more information on running PowerShell with execution policy bypassed, see [this blog post by NetSPI](https://blog.netspi.com/15-ways-to-bypass-the-powershell-execution-policy/).

BloodHound includes a customized version of [PowerView](https://github.com/PowerShellMafia/PowerSploit/blob/038adce56ebe3a2daf81962517123d9969463cea/Recon/PowerView.ps1) that implements the functionality to collect the data needed by BloodHound. Additionally, ./PowerShell/BloodHound.ps1 implements a function to assist in data collection and export.

**Invoke-BloodHound**

## Basic Usage
**Invoke-BloodHound** executes collection options necessary to populate the backend BloodHound database. With no options specified, by default it will gather all unrolled group membership information, all reachable domain trust information, and will gather all session/local admin data on all computers it can reach from your current domain. All data will be exported to CSV files in the current directory. The **-CSVFolder C:\Temp\** parameter will modify the folder that the files are output to, and **-CSVPrefix domainX** will prepend the specified flag to the beginning of each output file. 

To export directly to the Neo4j REST API, use the -URI and -UserPass arguments.

Cypher queries are built for each appropriate relationship to ingest, and the set of queries is 'batched' so '-Throttle X' queries are sent at a time in each batch request. All of the Cypher queries are jsonified using System.Web.Script.Serialization.javascriptSerializer. 

For user session data without a logon domain, by default the global catalog is used to attempt to deconflict what domain the user may be located in. If the user exists in more than one domain in the forest, a series of weights is used to modify the attack path likelihood. If you want to skip this global catalog deconfliction approach, specify the **-SkipGCDeconfliction** flag. 

### Collection Method Options

TODO: complete