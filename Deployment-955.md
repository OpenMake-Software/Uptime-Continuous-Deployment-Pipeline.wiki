## Deployment succeeded to Uptime Dev at 09/22/2017 15:05
### Change Requests
### Commit
```
INFO: Starting deployment #955
INFO: Deploying Application "Uptime War for Tomcat;2" into Environment "Uptime Dev"
INFO: Deploying Component WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component WebAppRunner;1 to Server tomcat-dev
INFO: Deployed File webapp-runner.jar -> tomcat-dev:/tmp/tomcat-dev/webapp-runner.jar
INFO: Deploying Component Uptime;2
INFO: Checked out /job//Uptime War/32/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Removing Component Uptime;1 from Server tomcat-dev
INFO: Removed file /tmp/tomcat-dev/uptime.war
Shutting down /tmp/tomcat-dev/webapp-runner.jar on port 45555 on Node Dev

INFO: Deploying Component Uptime;2 to Server tomcat-dev
INFO: Deployed File uptime.war -> tomcat-dev:/tmp/tomcat-dev/uptime.war
Sarting up /tmp/tomcat-dev/uptime.war on port 45555 on Node Dev
PID=24134

INFO: Time taken 0.160000 seconds
```
