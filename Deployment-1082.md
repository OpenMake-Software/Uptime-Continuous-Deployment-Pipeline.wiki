## Deployment succeeded to Uptime Integration at 10/11/2017 09:22
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1082
INFO: Deploying Application "Uptime War for Tomcat;8" into Environment "Uptime Integration"
WARNING: component 1602 'database updates;2' is not associated with any servers
INFO: Deploying rollback items of Component database updates;2
INFO: Item "Rollback": Checked out 0 file(s) from repository "Meister Build"
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/5/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Tomcat-WebAppRunner;1
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat2
INFO: Deployed File webapp-runner.jar -> tomcat2:/tmp/tomcat2/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat1
INFO: Deployed File webapp-runner.jar -> tomcat1:/tmp/tomcat1/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;8
INFO: Checked out /job//Uptime War/55/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component Uptime;8
INFO: Removing Component Uptime;9 from Server tomcat1
INFO: Removing Component Uptime;9 from Server tomcat2
INFO: Removed file /tmp/tomcat2/uptime.war
INFO: Removed file /tmp/tomcat1/uptime.war
INFO: Deploying Component Uptime;8 to Server tomcat2
INFO: Deploying Component Uptime;8 to Server tomcat1
INFO: Deployed File uptime.war -> tomcat1:/tmp/tomcat1/uptime.war
INFO: Deployed File uptime.war -> tomcat2:/tmp/tomcat2/uptime.war
Sarting up /tmp/tomcat1/uptime.war on port 45555 on Node Integration-55
PID=1404

Sarting up /tmp/tomcat2/uptime.war on port 45555 on Node Integration-55
PID=1401

INFO: Completed Parallel Deployment
INFO: Time taken 0.190000 seconds
```
