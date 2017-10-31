## Deployment succeeded to Uptime Dev at 10/31/2017 10:27
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1168
INFO: Deploying Application "Uptime War for Tomcat;12" into Environment "Uptime Dev"
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/8/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat-dev
INFO: Deployed File webapp-runner.jar -> tomcat-dev:/tmp/tomcat-dev/webapp-runner.jar
INFO: Deploying Component Uptime;12
INFO: Checked out /job//Uptime War/60/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Removing Component Uptime;11 from Server tomcat-dev
INFO: Removed file /tmp/tomcat-dev/uptime.war
Shutting down /tmp/tomcat-dev/webapp-runner.jar on port 45555 on Node Dev-60

INFO: Deploying Component Uptime;12 to Server tomcat-dev
INFO: Deployed File uptime.war -> tomcat-dev:/tmp/tomcat-dev/uptime.war
Sarting up /tmp/tomcat-dev/uptime.war on port 45555 on Node Dev-60
PID=9183

INFO: Time taken 0.110000 seconds
```
