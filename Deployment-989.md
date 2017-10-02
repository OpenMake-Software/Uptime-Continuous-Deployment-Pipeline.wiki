## Deployment succeeded to Uptime Dev at 09/27/2017 13:46
### Change Requests
## Change Requesti [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
## Change Requesti [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
### Commit
```
INFO: Starting deployment #989
INFO: Deploying Application "Uptime War for Tomcat;4" into Environment "Uptime Dev"
INFO: Deploying Component WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component WebAppRunner;1 to Server tomcat-dev
INFO: Deployed File webapp-runner.jar -> tomcat-dev:/tmp/tomcat-dev/webapp-runner.jar
INFO: Deploying Component Uptime;4
INFO: Checked out /job//Uptime War/37/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Removing Component Uptime;3 from Server tomcat-dev
INFO: Removed file /tmp/tomcat-dev/uptime.war
Shutting down /tmp/tomcat-dev/webapp-runner.jar on port 45555 on Node Dev

INFO: Deploying Component Uptime;4 to Server tomcat-dev
INFO: Deployed File uptime.war -> tomcat-dev:/tmp/tomcat-dev/uptime.war
Sarting up /tmp/tomcat-dev/uptime.war on port 45555 on Node Dev
PID=3663

INFO: Time taken 0.150000 seconds
```
