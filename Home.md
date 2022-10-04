## Contents
1. <a href="#architecture">Architectural Overview</a>
   1. <a href="#another-level">Another Level</a>
1. <a href="#upgrade">LANSA Version Upgrade Process</a>

<a name="architecture" />

## Architectural Overview

The main concept to understand is that resources are left in place. They are merely stopped at the completion of the pipeline, and even that is optional. Each stack is responsible for testing a Version of LANSA. Currently that's EPC150050. The VM has had LANSA installed to that level in each LANSA system and thus all the databases are at that level. AN image was then taken of that VM and the current VM was started using that image. And the databases need to be backed up to S3 using a script (not yet done). This is the state that is restored when required. The Database contents is altered by test cases and each test case is responsible for ensuring that the state of the data and tables being used are what the test case expects, no matter the result of the previous run of that test. That is, the tests need to be idempotent.

### Tagging

All resource are tagged with LansaVersion = [LANSA Version number]. E.g. LansaVersion = 150050

### Database backups

Databases are backed up to S3 bucket `s3://lansa-us-east-1/db-regression-test/backups/[lansa Version]/[database type]`. e.g. `s3://lansa-us-east-1/db-regression-test/backups/150050/oracle`

<a name="another-level" />

### Another Level

Text on another level

<a name="upgrade" />

## LANSA Version Upgrade Process

This is the main process through which the resources are created using the templates.

Lets use the example of upgrading from EPC150050 to EPC150060.
