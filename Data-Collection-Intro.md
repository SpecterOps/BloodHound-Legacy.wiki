#Data Collection Intro

BloodHound requires data from an Active Directory environment in order to function. Data collection is made simple with the custom PowerShell ingestor. The ingestor is located in the BloodHound repo at /src/PowerShell/BloodHound.ps1.

**PowerShell execution policy**

PowerShell by default will not allow execution of PowerShell scripts; however, bypassing this restriction is very simple in most instances. Typically you will be able to enter a PowerShell runspace without this restriction by running:

    `PS C:\> PowerShell -Exec Bypass`

For more options, see [this great blog post](https://blog.netspi.com/15-ways-to-bypass-the-powershell-execution-policy/) from NetSPI on 15 different ways to bypass PowerShell execution policy.