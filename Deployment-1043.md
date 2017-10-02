## Deployment succeeded to Uptime Testing at 09/27/2017 15:53
### Change Requests
## Change Requesti [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
## Change Requesti [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
### Commit
```
INFO: Starting deployment #1043
INFO: Deploying Application "Uptime War for Tomcat;4" into Environment "Uptime Testing"
INFO: Deploying Component WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component WebAppRunner;1
INFO: Deploying Component WebAppRunner;1 to Server tomcat3
INFO: Deployed File webapp-runner.jar -> tomcat3:/tmp/tomcat3/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat4
INFO: Deployed File webapp-runner.jar -> tomcat4:/tmp/tomcat4/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat6
INFO: Deployed File webapp-runner.jar -> tomcat6:/tmp/tomcat6/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat5
INFO: Deployed File webapp-runner.jar -> tomcat5:/tmp/tomcat5/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;4
INFO: Checked out /job//Uptime War/48/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component Uptime;4
INFO: Removing Component Uptime;3 from Server tomcat5
INFO: Removing Component Uptime;3 from Server tomcat4
INFO: Removing Component Uptime;3 from Server tomcat6
INFO: Removing Component Uptime;3 from Server tomcat3
INFO: Removed file /tmp/tomcat4/uptime.war
INFO: Removed file /tmp/tomcat5/uptime.war
INFO: Removed file /tmp/tomcat3/uptime.war
INFO: Removed file /tmp/tomcat3/uptime.war
Shutting down /tmp/tomcat4/webapp-runner.jar on port 45555 on Node Testing-4

Shutting down /tmp/tomcat6/webapp-runner.jar on port 45555 on Node Testing-6

Shutting down /tmp/tomcat3/webapp-runner.jar on port 45555 on Node Testing-3

Shutting down /tmp/tomcat5/webapp-runner.jar on port 45555 on Node Testing-5

INFO: Deploying Component Uptime;4 to Server tomcat4
INFO: Deploying Component Uptime;4 to Server tomcat6
INFO: Deploying Component Uptime;4 to Server tomcat5
INFO: Deploying Component Uptime;4 to Server tomcat3
INFO: Deployed File uptime.war -> tomcat4:/tmp/tomcat4/uptime.war
INFO: Deployed File uptime.war -> tomcat6:/tmp/tomcat6/uptime.war
INFO: Deployed File uptime.war -> tomcat5:/tmp/tomcat5/uptime.war
INFO: Deployed File uptime.war -> tomcat3:/tmp/tomcat3/uptime.war
Sarting up /tmp/tomcat4/uptime.war on port 45555 on Node Testing-4
PID=5536

Sarting up /tmp/tomcat5/uptime.war on port 45555 on Node Testing-5
PID=25720<BR/
Sarting up /tmp/tomcat3/uptime.war on port 45555 on Node Testing-3
PID=5610

Sarting up /tmp/tomcat6/uptime.war on port 45555 on Node Testing-6
PID=25690

INFO: Completed Parallel Deployment
INFO: Time taken 0.290000 seconds
```
