## Contents
1. <a href="#architecture">Architectural Overview</a>
1. <a href="#pipeline">Pipeline</a>
1. <a href="#upgrade">LANSA Version Upgrade Process</a>

<a name="architecture" />

## Architectural Overview

The main concept to understand is that resources are left in place. They are merely stopped at the completion of the pipeline, and even that is optional. Each stack is responsible for testing a Version of LANSA. Currently that's EPC150050. The VM has had LANSA installed to that level in each LANSA system and thus all the databases are at that level. An image was then taken of that VM and the current VM was started using that image. And the databases need to be backed up to S3 using a script (not yet done). This is the state that is restored when required. The Database contents is altered by test cases and each test case is responsible for ensuring that the state of the data and tables being used are what the test case expects, no matter the result of the previous run of that test. That is, the tests need to be idempotent. Thus there is no need to backup the database after the initial install of LANSA or EPC installs.

### Region

All resources are in the us-east-1 region.

### Tagging

All resources are tagged with LansaVersion = [LANSA Version number]. E.g. LansaVersion = 150050

AWS external databases are tagged with RDS_KEEP_STOPPED=YES. This will ensure that the databases are kept stopped, as they will be started for the maintenance window and must be stopped after the window closes.

### Databases

#### Naming

SQLAZURE - dbregressiontest/[lansa version]

ODBCORACLE - ora[lansa version]

MySQL - mysql[lansa version]

#### Database backups

Databases are backed up to S3 bucket `s3://lansa-us-east-1/db-regression-test/backups/[lansa Version]/[database type]`. e.g. `s3://lansa-us-east-1/db-regression-test/backups/150050/oracle`

#### New database

None of this should be required as it should be restored from the database backups.

**SQLAZURE**

```
create login [PCXUSER2] with password='Pcxuser@122robg'
use dbregressiontest
CREATE USER pcxuser2 FROM LOGIN pcxuser2;
EXEC sp_addrolemember 'db_owner', 'pcxuser2';
```

<a name="pipeline" />

## Pipeline

### Pipeline Parameters

**DatabaseType** - Use same names as LANSA uses for its runtime parameter. As follows with the LANSA system root paths alongside

Limited to these values, and its a multi-select list:
| Database Type | System Root Path
|:------------- |:-------------
| SQLAZURE | C:\Program Files (x86)\AZURESQL
| MSSQLS | C:\Program Files (x86)\LANSA
| ODBCORACLE | C:\Program Files (x86)\ORACLE
| SQLANYWHERE | C:\Program Files (x86)\SQLANYWHERE
| MYSQL | C:\Program Files (x86)\MySQL
| DB2ISERIES | n/a

Note that the ODBC 32 bit DSNs are the same name as the last element of the `System Root Path` above. E.g. `SQLAZURE` Database Type uses DSN `AZURESQL`

**LansaVersion**

150050 (default)

Will increase the codified list as and when they are available.
And any typed in value

**Compile Flag** - Either True or False

**Test Flag** - Either True or False

**Stop Resources Flag** - Either True or False

### How to Compile & Execute Tests

The VM to use is located by matching the LansaVersion tag.

When a Database Type is chosen, the tests are run in its own LANSA system as a Primary test and also in the MSSQLS configuration as a SuperServer test, except for DB2ISERIES which is only run as a SuperServer test..

The MSSQL configuration has the file C:\Program Files (x86)\LANSA\Verifier_Connection.dat. This describes the available SuperServer connections. Its default configuration SHOULD be this - that is, all connections are commented out with a ';'. And that cannot be presumed. When editing the file to configure the SuperServer tests to run, find the line with the matching LU Name for EVERY LU, and ensure that required environments do NOT have the ';' and environments that are not required DO have the ';'.

```
; Common connection file can be set up under registry: "HKLM/Software/LANSA/LX_VT_CVL" to the connecton file name, eg: "../xyz.dat".
;
; <LU Name - 20>    <User Id - 20>      <Password - 20>     <Client-to-Server Table - Char(10)> <Server-to-Client Table - Char(10)>
;------------------|-------------------|-------------------|---------|---------|
;LANSA01_DEVPGMLIB   DEVUSER             DUMMY
;TestPrimaryMSSQLS   PCXUSER2            Pcxuser@122robg
;TestSecondaryAZUR   PCXUSER2            Pcxuser@122robg
;TestSecondarySQLA   PCXUSER2            Pcxuser@122robg
;TestSecondaryMySQ   PCXUSER2            Pcxuser@122robg
;TestSecondaryORA    PCXUSER2            Pcxuser@122robg
```

An environment is enabled by removing the leading ';'.

The mapping from Database Type to Connection LU Name is as follows:

| Database Type | LU Name
|:------------- |:-------------
| DB2ISERIES | LANSA01_DEVPGMLIB
| MSSQLS | TestPrimaryMSSQLS   
| SQLAZURE | TestSecondaryAZUR
| SQLANYWHERE | TestSecondarySQLA   
| MYSQL | TestSecondaryMySQ   
| ODBCORACLE | TestSecondaryORA    

#### Using the db-test.ps1 script to compile and execute the tests

To compile and execute the tests, execute the PowerShell script <LANSA Root>\lansa\VersionControl\Scripts\db-test.ps1.

The only parameters required to be passed in are:

| Parameter | Values
|:--------- |:------
| Compile | True or False
| Test | True or False

<a name="upgrade" />

## LANSA Version Upgrade Process

This is the main process through which the resources are created using the templates.

[Passwords](passwords) are in AWS Secrets Manager. [Default stack parameters](Stack-Standard-Configuration-Parameters) are stored in AWS Systems Manager Parameter Store.

Lets use the example of upgrading from EPC150050 to EPC150060.

1. Create stack 150060 using 150050 backups. This is a script that is run from a developer's Windows machine. Its not part of the pipeline. Once all the resources are up and running, the LANSA systems on the VM that use the external databases are updated, using a script, with the connection details of those external database. This entails updating the ODBC DSN. The script is run using AWS Systems Manager. So this whole step is controlled as a whole and implemented as one process. This is also the same script which is executed by the DevOps pipeline to ensure that all the resources exist and are running. Yes, databases may be started that are not used, and that keeps the script simple. This is the command `.\aws_stack_provision.ps1 150060 150050`. The script sets the default region to `us-east-1`. And also create the Azure resources: `.\azure_stack_provision.ps1 150060 150050 <db userid> <db password>` (Note that the azure script may be run on the VM created by the AWS script).
2. Architect/Administrator runs the pipeline to configure the VM. Don't run the Compile/Test Stage.
3. Architect/Administrator installs the new LANSA Version. E.g. EPC150060 on every LANSA system on the VM and runs tests as desired. This is repeated until the final version of the EPC is released. Also note that any development work should be done on this VM. Prior versions should be left as they are, apart from applying patches.
4. Once the EPC is released, a script is run by the Architect to backup all the databases to the 150060 S3 bucket. `.\aws_rds_snapshot_creation.ps1 150060` and `.\azuredatabasebackup.ps1 150060`. Note that if a backup has already been done then the existing backup must be removed. For Azure that requires renaming the bacpac file in Azure Storage. See Azure Storage Explorer azuresqlbackup Quick access on ROBGW10. For AWS that requires deleting the snapshot that has the same name as the database:
![image](https://user-images.githubusercontent.com/4089160/208349426-629bad54-f1a3-48e1-88cf-62a87608cffa.png)

5. The architect bakes the new VM Image for 150060 and tags it LansaVersion=150060.
6. New VM is started by architect from the 150060 image and the VM is tagged LansaVersion=150060