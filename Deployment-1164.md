## Deployment succeeded to Uptime Dev at 10/31/2017 10:03
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1164
INFO: Deploying Application "Uptime War for Tomcat;11" into Environment "Uptime Dev"
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/8/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat-dev
INFO: Deployed File webapp-runner.jar -> tomcat-dev:/tmp/tomcat-dev/webapp-runner.jar
INFO: Deploying Component Uptime;11
INFO: Checked out /job//Uptime War/59/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
Shutting down /tmp/tomcat-dev/webapp-runner.jar on port 45555 on Node Dev-59

INFO: Deploying Component Uptime;11 to Server tomcat-dev
INFO: Deployed File uptime.war -> tomcat-dev:/tmp/tomcat-dev/uptime.war
Sarting up /tmp/tomcat-dev/uptime.war on port 45555 on Node Dev-59
PID=8983

INFO: Time taken 0.110000 seconds
```
