## Deployment succeeded to Uptime Dev at 11/15/2017 11:50
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
### Commit
```
INFO: Starting deployment #1433
INFO: Deploying Application "Uptime War for Tomcat;4" into Environment "Uptime Dev"
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/9/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat-dev
INFO: Deployed File webapp-runner.jar -> tomcat-dev:/tmp/tomcat-dev/webapp-runner.jar
INFO: Deploying Component Uptime;4
INFO: Checked out /job//Uptime War/48/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Removing Component Uptime;12 from Server tomcat-dev
INFO: Removed file /tmp/tomcat-dev/uptime.war
INFO: Deploying Component Uptime;4 to Server tomcat-dev
INFO: Deployed File uptime.war -> tomcat-dev:/tmp/tomcat-dev/uptime.war
Starting Up
java -DTCNODE=Dev-48 -jar webapp-runner.jar --port 45555 /tmp/tomcat-dev/uptime.war
PID=8555

INFO: Time taken 0.140000 seconds
```
