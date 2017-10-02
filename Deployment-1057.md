## Deployment succeeded to Uptime Integration at 09/27/2017 17:12
### Change Requests
## Change Requesti [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
## Change Requesti [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
## Change Requesti [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1057
INFO: Deploying Application "Uptime War for Tomcat;7" into Environment "Uptime Integration"
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Tomcat-WebAppRunner;1
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat2
INFO: Deployed File webapp-runner.jar -> tomcat2:/tmp/tomcat2/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat1
INFO: Deployed File webapp-runner.jar -> tomcat1:/tmp/tomcat1/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;7
INFO: Checked out /job//Uptime War/53/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component Uptime;7
INFO: Removing Component Uptime;6 from Server tomcat1
INFO: Removing Component Uptime;6 from Server tomcat2
INFO: Removed file /tmp/tomcat2/uptime.war
INFO: Removed file /tmp/tomcat1/uptime.war
Shutting down /tmp/tomcat2/webapp-runner.jar on port 45555 on Node Integration-53

Shutting down /tmp/tomcat1/webapp-runner.jar on port 45555 on Node Integration-53

INFO: Deploying Component Uptime;7 to Server tomcat1
INFO: Deploying Component Uptime;7 to Server tomcat2
INFO: Deployed File uptime.war -> tomcat2:/tmp/tomcat2/uptime.war
INFO: Deployed File uptime.war -> tomcat1:/tmp/tomcat1/uptime.war
Sarting up /tmp/tomcat1/uptime.war on port 45555 on Node Integration-53
PID=7699

Sarting up /tmp/tomcat2/uptime.war on port 45555 on Node Integration-53
PID=7762

INFO: Completed Parallel Deployment
INFO: Time taken 0.190000 seconds
```
