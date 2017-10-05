This page is dedicated to windows clients specific troubleshooting. 

Task scheduler
=============

**SYSTEM** account rights to logon as batch jobs. 

If for some reason windows doesn't allow SYSTEM to run **burp.exe** as job in task scheduler, check the following: 

Open gpedit.msc :

     Windows Settings/Security Settings/Local Policies/User Rights Assignment/Logon As Batch Job 

You can add **SYSTEM** account on local computer. 

Or you can also add **SYSTEM** account to Backup operators group (should have same effect). 

Task scheduler executes burp job even when running
--------------------------------------------------

This causes some strange behaviours on burp client, like it breaking, hanging, or just not doing anything without any apparent reason. 

Affects Windows Vista, 7, 2008, 2008R2.

**Error Value: 2147750687**

Solution 1:

https://support.microsoft.com/en-us/help/2461249/the-task-scheduler-service-runs-the-same-job-two-times-in-windows-serv

download the patch from "Hotfix Download Available" link on top of the page. 

# Interaction with anti-virus programs
## Dr.Web
If burp client hangs during backup (just stops doing anything until server drops connection because of inactivity), you may need to add full path to burp executable (e.g. `C:\Program Files\Burp\bin\burp.exe`) to the exception list of **SpIDer Gate**.
