## Deployment succeeded to Uptime Dev at 10/11/2017 09:21
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1081
INFO: Deploying Application "Uptime War for Tomcat;10" into Environment "Uptime Dev"
WARNING: component 1602 'database updates;2' is not associated with any servers
INFO: Deploying roll-forward items of Component database updates;2
INFO: Item "Roll Forward": Checked out 0 file(s) from repository "Meister Build"
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/5/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat-dev
INFO: Deployed File webapp-runner.jar -> tomcat-dev:/tmp/tomcat-dev/webapp-runner.jar
INFO: Deploying Component Uptime;10
INFO: Checked out /job//Uptime War/57/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Removing Component Uptime;9 from Server tomcat-dev
INFO: Removed file /tmp/tomcat-dev/uptime.war
INFO: Deploying Component Uptime;10 to Server tomcat-dev
INFO: Deployed File uptime.war -> tomcat-dev:/tmp/tomcat-dev/uptime.war
Sarting up /tmp/tomcat-dev/uptime.war on port 45555 on Node Dev-57
PID=1435

INFO: Time taken 0.280000 seconds
```
