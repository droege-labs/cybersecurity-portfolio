#Securing File and Directory Permissions on a Linux System
Role: Junior Security Analyst
Domain: Access Control / Linux Security
Skills: Linux CLI, Permission Auditing, Least Privilege

##Objective
Identify and remediate overly permissive file and directory permissions within a Linux project directory to reduce the risk of unauthorized access and modification.

##Environment & Tools
Linux operating system
Command-line interface
'ls -la'
'chmod'

##Scenario
The research team reported that permissions within the 'projects' directory did not align with the organization’s access control policy. Several files and directories appeared to grant broader access than required, increasing the risk of unauthorized modification or data exposure.
My task was to audit existing permissions, identify access control issues, and apply corrections that enforce the principle of least privilege.

##Actions Taken
###1. Audited File and Directory Permissions
I performed an initial audit of the projects directory, including hidden files, using:
'ls -la'
This provided visibility into file ownership, permission sets, and the presence of hidden files that could otherwise be overlooked.
