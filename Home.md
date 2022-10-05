## Contents
1. <a href="#architecture">Architectural Overview</a>
   1. <a href="#another-level">Another Level</a>
1. <a href="#pipeline">Pipeline</a>
1. <a href="#upgrade">LANSA Version Upgrade Process</a>

<a name="architecture" />

## Architectural Overview

The main concept to understand is that resources are left in place. They are merely stopped at the completion of the pipeline, and even that is optional. Each stack is responsible for testing a Version of LANSA. Currently that's EPC150050. The VM has had LANSA installed to that level in each LANSA system and thus all the databases are at that level. AN image was then taken of that VM and the current VM was started using that image. And the databases need to be backed up to S3 using a script (not yet done). This is the state that is restored when required. The Database contents is altered by test cases and each test case is responsible for ensuring that the state of the data and tables being used are what the test case expects, no matter the result of the previous run of that test. That is, the tests need to be idempotent.

### Region

All resources are in the us-east-1 region.

### Tagging

All resources are tagged with LansaVersion = [LANSA Version number]. E.g. LansaVersion = 150050

AWS external databases are tagged with RDS_KEEP_STOPPED=YES. This will ensure that the databases are kept stopped, as they will be started for the maintenance window and must be stopped after the window closes.

### Database backups

Databases are backed up to S3 bucket `s3://lansa-us-east-1/db-regression-test/backups/[lansa Version]/[database type]`. e.g. `s3://lansa-us-east-1/db-regression-test/backups/150050/oracle`

<a name="another-level" />

### Another Level

Text on another level

<a name="pipeline" />

## Pipeline

DatabaseType - Use same names as LANSA uses for its runtime parameter. As follows with the LANSA installs 

- SQLAZURE
- MSSQLS
- ODBCORACLE
- SQLANYWHERE
- MYSQL
- DB2ISERIES

<a name="upgrade" />

## LANSA Version Upgrade Process

This is the main process through which the resources are created using the templates.

Lets use the example of upgrading from EPC150050 to EPC150060.

1. Create stack 150060 using 150050 backups. This is a script that is run from a developer's Windows machine. Its not part of the pipeline. Once all the resources are up and running, the LANSA systems on the VM that use the external databases are updated, using a script, with the connection details of those external database. This entails updating the ODBC DSN. The script is run use AWS Systems Manager. So this whole step is controlled as a whole and implemented as one process. This is also the same script which is executed by the DevOps pipeline to ensure that all the resources exist and are running. Yes, databases may be started that are not used, and that keeps the script simple.
2. Architect/Administrator installs EPC150060 on every LANSA system on the VM.
3. Script is run by Architect to backup all the databases to the 150060 S3 bucket.
4. The architect bakes the new VM Image for 150060 and tags it LansaVersion=150060.
5. New VM is started by architect from the 150060 image and the VM is tagged LansaVersion=150060