## Deployment failed to AWS Dev at 06/21/2017 15:26
### Change Requests
### Commit
```
INFO: Starting deployment #729
INFO: Deploying Application "Uptime War for Tomcat" into Environment "AWS Dev"
WARNING: component 1742 'Uptime Install' is not associated with any servers
INFO: Deploying Component Uptime Install
GET /job//Uptime%20War/0/artifact/appspec.yml HTTP/1.1<br/>Host: rocket returns status 404<br/>
INFO: Item "Uptime CodeDeploy Install App Spec": Checked out 0 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Uptime
INFO: Checked out /job//Uptime War/14/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Uptime to Server AWS Dev
INFO: Deployed File uptime.war -> AWS Dev:/tmp/aws\uptime.war
Exception at line 4 of "action89402.dm":   set ZipName = ${server.basename(${dep.files[0]})}>>>.<<<zip;<br/>syntax error, unexpected '.'<br/>
INFO: Time taken 0.070000 seconds
```
