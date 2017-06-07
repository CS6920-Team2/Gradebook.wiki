# Dev Overview
## Third party tools
### DbUp (https://dbup.github.io/)
We're using DbUp as our db migration script manager.  It's built into a console app so that we have the flexibility of running it independent of the solution if needed.  The only requirement is that the default database is located at localDomain\MSSQLSERVER

All db scripts should be checked into the Gradebook\GradeBook\DbUpRunner\Scripts folder with the following naming scheme.
SprintNumber_SprintScriptCount_BriefDescription 
e.g. 
0_000_ADDING_FIRST_TABLE

0_001_ADDING_SECOND_TABLE

1_000_ADDING_ANOTHER_TABLE_FOR_SPRINT_ONE

Don't forget to check your script name prior to checking into the repo!

### Dapper(https://github.com/StackExchange/Dapper)
We're using Dapper as our ORM to interact with the db.  This should only be used within data layer components/services.

### MS SQL Server
We're using Microsoft SQL Server for our db environment

### Visual Studio 2017
We're using Visual Studio 2017 as our IDE