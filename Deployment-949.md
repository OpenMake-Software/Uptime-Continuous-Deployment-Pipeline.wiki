## Deployment succeeded to Uptime Integration at 09/22/2017 12:18
### Change Requests
### Commit
```
INFO: Starting deployment #949
INFO: Deploying Application "Uptime War for Tomcat;1" into Environment "Uptime Integration"
INFO: Deploying Component WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component WebAppRunner;1
INFO: Deploying Component WebAppRunner;1 to Server tomcat2
INFO: Deployed File webapp-runner.jar -> tomcat2:/tmp/tomcat2/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat3
INFO: Deployed File webapp-runner.jar -> tomcat3:/tmp/tomcat3/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat4
INFO: Deployed File webapp-runner.jar -> tomcat4:/tmp/tomcat4/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat1
INFO: Deployed File webapp-runner.jar -> tomcat1:/tmp/tomcat1/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;1
INFO: Checked out /job//Uptime War/29/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Uptime;1
Shutting down /tmp/tomcat2/webapp-runner.jar on port 45252

INFO: Deploying Component Uptime;1 to Server tomcat2
INFO: Deployed File uptime.war -> tomcat2:/tmp/tomcat2/uptime.war
Sarting up /tmp/tomcat2/uptime.war on port 45252
PID=24338

Shutting down /tmp/tomcat3/webapp-runner.jar on port 45353

INFO: Deploying Component Uptime;1 to Server tomcat3
INFO: Deployed File uptime.war -> tomcat3:/tmp/tomcat3/uptime.war
Sarting up /tmp/tomcat3/uptime.war on port 45353
PID=3424

Shutting down /tmp/tomcat4/webapp-runner.jar on port 45454

INFO: Deploying Component Uptime;1 to Server tomcat4
INFO: Deployed File uptime.war -> tomcat4:/tmp/tomcat4/uptime.war
Sarting up /tmp/tomcat4/uptime.war on port 45454
PID=24168

Shutting down /tmp/tomcat1/webapp-runner.jar on port 45151

INFO: Deploying Component Uptime;1 to Server tomcat1
INFO: Deployed File uptime.war -> tomcat1:/tmp/tomcat1/uptime.war
Sarting up /tmp/tomcat1/uptime.war on port 45151
PID=3689

INFO: Completed Parallel Deployment
INFO: Time taken 0.220000 seconds
```
