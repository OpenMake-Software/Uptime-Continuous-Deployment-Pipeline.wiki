## Deployment succeeded to Uptime Testing at 09/27/2017 12:53
### Change Requests
### Commit
```
INFO: Starting deployment #985
INFO: Deploying Application "Uptime War for Tomcat;3" into Environment "Uptime Testing"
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
INFO: Deploying Component Uptime;3
INFO: Checked out /job//Uptime War/36/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component Uptime;3
INFO: Removing Component Uptime;2 from Server tomcat4
INFO: Removing Component Uptime;2 from Server tomcat6
INFO: Removing Component Uptime;2 from Server tomcat3
INFO: Removing Component Uptime;2 from Server tomcat5
INFO: Removed file /tmp/tomcat4/uptime.war
INFO: Removed file /tmp/tomcat5/uptime.war
INFO: Removed file /tmp/tomcat6/uptime.war
INFO: Removed file /tmp/tomcat3/uptime.war
INFO: Deploying Component Uptime;3 to Server tomcat4
INFO: Deploying Component Uptime;3 to Server tomcat6
INFO: Deploying Component Uptime;3 to Server tomcat3
INFO: Deploying Component Uptime;3 to Server tomcat5
INFO: Deployed File uptime.war -> tomcat4:/tmp/tomcat4/uptime.war
INFO: Deployed File uptime.war -> tomcat6:/tmp/tomcat6/uptime.war
INFO: Deployed File uptime.war -> tomcat3:/tmp/tomcat3/uptime.war
INFO: Deployed File uptime.war -> tomcat5:/tmp/tomcat5/uptime.war
Sarting up /tmp/tomcat4/uptime.war on port 45555 on Node
PID=2921

Sarting up /tmp/tomcat3/uptime.war on port 45555 on Node
PID=2920

Sarting up /tmp/tomcat5/uptime.war on port 45555 on Node
PID=23122

Sarting up /tmp/tomcat6/uptime.war on port 45555 on Node
PID=23119

INFO: Completed Parallel Deployment
INFO: Time taken 0.270000 seconds
```
