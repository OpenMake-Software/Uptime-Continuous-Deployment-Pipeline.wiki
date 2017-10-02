## Deployment succeeded to Uptime Testing at 09/26/2017 17:59
### Change Requests
### Commit
```
INFO: Starting deployment #973
INFO: Deploying Application "Uptime War for Tomcat;2" into Environment "Uptime Testing"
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
INFO: Deploying Component Uptime;2
INFO: Checked out /job//Uptime War/32/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Uptime;2
Shutting down /tmp/tomcat3/webapp-runner.jar on port 45555 on Node

INFO: Deploying Component Uptime;2 to Server tomcat3
INFO: Deployed File uptime.war -> tomcat3:/tmp/tomcat3/uptime.war
Sarting up /tmp/tomcat3/uptime.war on port 45555 on Node
PID=3338

Shutting down /tmp/tomcat4/webapp-runner.jar on port 45555 on Node

INFO: Deploying Component Uptime;2 to Server tomcat4
INFO: Deployed File uptime.war -> tomcat4:/tmp/tomcat4/uptime.war
Sarting up /tmp/tomcat4/uptime.war on port 45555 on Node
PID=3340

Shutting down /tmp/tomcat6/webapp-runner.jar on port 45555 on Node

INFO: Deploying Component Uptime;2 to Server tomcat6
INFO: Deployed File uptime.war -> tomcat6:/tmp/tomcat6/uptime.war
Sarting up /tmp/tomcat6/uptime.war on port 45555 on Node
PID=3072

Shutting down /tmp/tomcat5/webapp-runner.jar on port 45555 on Node

INFO: Deploying Component Uptime;2 to Server tomcat5
INFO: Deployed File uptime.war -> tomcat5:/tmp/tomcat5/uptime.war
Sarting up /tmp/tomcat5/uptime.war on port 45555 on Node
PID=3094

INFO: Completed Parallel Deployment
INFO: Time taken 0.190000 seconds
```
