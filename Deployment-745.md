## Deployment failed to AWS Dev at 06/22/2017 09:55
### Change Requests
### Commit
```
INFO: Starting deployment #745
INFO: Deploying Application "Uptime War for Tomcat" into Environment "AWS Dev"
INFO: Deploying Component Uptime Install
INFO: Checked out /job//Uptime War/18/artifact/appspec.yml;0
INFO: Item "Uptime CodeDeploy Install App Spec": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Uptime Install to Server AWS Dev
INFO: Deployed File appspec.yml -> AWS Dev:/tmp/aws\appspec.yml
INFO: Deploying Component Uptime
INFO: Checked out /job//Uptime War/18/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Uptime to Server AWS Dev
INFO: Deployed File uptime.war -> AWS Dev:/tmp/aws\uptime.war
Exception at line 3 of "action89402.dm":   if (${environment.name}  =>>>=<<<  "AWS Dev") {<br/>syntax error, unexpected '='<br/>
INFO: Time taken 0.070000 seconds
```
