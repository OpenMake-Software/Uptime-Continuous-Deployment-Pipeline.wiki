## Deployment succeeded to Uptime Integration at 09/21/2017 14:12
### Change Requests
### Commit
```
INFO: Starting deployment #928
INFO: Deploying Application "Uptime War for Tomcat" into Environment "Redhat-local"
INFO: Deploying Component WebAppRunner
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
WARNING: No credentials for Server 'tomcat4' - unable to deploy
WARNING: No credentials for Server 'tomcat2' - unable to deploy
WARNING: No credentials for Server 'tomcat3' - unable to deploy
INFO: Deploying Component WebAppRunner to Server tomcat1
INFO: Deployed File webapp-runner.jar -> tomcat1:/tmp/tomcat1/webapp-runner.jar
INFO: Deploying Component Uptime
INFO: Checked out /job//Uptime War/26/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
WARNING: No credentials for Server 'tomcat4' - unable to deploy
WARNING: No credentials for Server 'tomcat2' - unable to deploy
WARNING: No credentials for Server 'tomcat3' - unable to deploy
INFO: Deploying Component Uptime to Server tomcat1
INFO: Deployed File uptime.war -> tomcat1:/tmp/tomcat1/uptime.war
Sarting up /tmp/tomcat1/uptime.war on port 5151
PID=7590

INFO: Time taken 0.120000 seconds
```
