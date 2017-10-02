## Deployment succeeded to Uptime Integration at 09/22/2017 10:05
### Change Requests
### Commit
```
INFO: Starting deployment #938
INFO: Deploying Application "Uptime War for Tomcat;1" into Environment "Uptime Integration"
INFO: Deploying Component WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component WebAppRunner;1
INFO: Removing Component WebAppRunner from Server tomcat2
INFO: Removing Component WebAppRunner from Server tomcat1
INFO: Removing Component WebAppRunner from Server tomcat4
INFO: Removing Component WebAppRunner from Server tomcat3
INFO: Deploying Component WebAppRunner;1 to Server tomcat2
INFO: Deployed File webapp-runner.jar -> tomcat2:/tmp/tomcat2/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat1
INFO: Deploying Component WebAppRunner;1 to Server tomcat4
INFO: Deployed File webapp-runner.jar -> tomcat1:/tmp/tomcat1/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat3
INFO: Deployed File webapp-runner.jar -> tomcat4:/tmp/tomcat4/webapp-runner.jar
INFO: Deployed File webapp-runner.jar -> tomcat3:/tmp/tomcat3/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;1
INFO: Checked out /job//Uptime War/29/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component Uptime;1
INFO: Removing Component Uptime from Server tomcat1
INFO: Removing Component Uptime from Server tomcat2
INFO: Removing Component Uptime from Server tomcat3
INFO: Removing Component Uptime from Server tomcat4
INFO: Deploying Component Uptime;1 to Server tomcat1
INFO: Deploying Component Uptime;1 to Server tomcat2
INFO: Deployed File uptime.war -> tomcat1:/tmp/tomcat1/uptime.war
INFO: Deploying Component Uptime;1 to Server tomcat3
INFO: Deployed File uptime.war -> tomcat2:/tmp/tomcat2/uptime.war
INFO: Deploying Component Uptime;1 to Server tomcat4
INFO: Deployed File uptime.war -> tomcat3:/tmp/tomcat3/uptime.war
INFO: Deployed File uptime.war -> tomcat4:/tmp/tomcat4/uptime.war
Sarting up /tmp/tomcat1/uptime.war on port 45151
PID=15547

Sarting up /tmp/tomcat2/uptime.war on port 45252
PID=15600

Sarting up /tmp/tomcat3/uptime.war on port 45353
PID=15653

Sarting up /tmp/tomcat4/uptime.war on port 45454
PID=15712

INFO: Completed Parallel Deployment
INFO: Time taken 0.260000 seconds
```
