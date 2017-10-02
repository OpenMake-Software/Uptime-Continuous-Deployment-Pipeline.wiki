## Deployment succeeded to Uptime Production at 09/27/2017 12:54
### Change Requests
### Commit
```
INFO: Starting deployment #986
INFO: Deploying Application "Uptime War for Tomcat;3" into Environment "Uptime Production"
INFO: Deploying Component WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component WebAppRunner;1
INFO: Deploying Component WebAppRunner;1 to Server tomcat7
INFO: Deployed File webapp-runner.jar -> tomcat7:/tmp/tomcat7/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat14
INFO: Deployed File webapp-runner.jar -> tomcat14:/tmp/tomcat14/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat8
INFO: Deployed File webapp-runner.jar -> tomcat8:/tmp/tomcat8/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat10
INFO: Deployed File webapp-runner.jar -> tomcat10:/tmp/tomcat10/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat13
INFO: Deployed File webapp-runner.jar -> tomcat13:/tmp/tomcat13/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat9
INFO: Deployed File webapp-runner.jar -> tomcat9:/tmp/tomcat9/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat11
INFO: Deployed File webapp-runner.jar -> tomcat11:/tmp/tomcat11/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat12
INFO: Deployed File webapp-runner.jar -> tomcat12:/tmp/tomcat12/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;3
INFO: Checked out /job//Uptime War/36/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component Uptime;3
INFO
INFO: Re
INFO: Removing Component Uptime;2 from Server tomcat11
INFO: Removing Component Uptime;2 from Server tomcat9
INFO: Removing Component Uptime;2 from Server tomcat7
INFO: Removing Component Uptime;2 from Server tomcat14
INFO: Removing Component Uptime;2 from Server tomcat10
INFO: Removing Component Uptime;2 from Server tomcat12
INFO: Removed file /tmp/tomcat8/uptime.war
INFO: Removed file /tmp/tomcat12/uptime.war
INFO: Removed file /tmp/tomcat9/uptime.war
INFO: Removed file /tmp/tomcat14/uptime.war
INFO: Removed file /tmp/tomcat11/uptime.war
INFO: Removed file /tmp/tomcat7/uptime.war
INFO: Removed file /tmp/tomcat13/uptime.war
INFO: Removed file /tmp/tomcat10/uptime.war
INFO: Deploying Component Uptime;3 to Server tomcat7
INFO: Deploying Component Uptime;3 to Server tomcat12
INFO: Deploying Component Uptime;3 to Server tomcat11
INFO: Deploying Component Uptime;3 to Server tomcat9
INFO: Deploying Component Uptime;3 to Server tomcat13
INFO: Deploying Component Uptime;3 to Server tomcat10
INFO: Deploying Component Uptime;3 to Server tomcat8
INFO: Deploying Component Uptime;3 to Server tomcat14
INFO: Deployed File uptime.war -> tomcat7:/tmp/tomcat7/uptime.war
INFO: Deployed File uptime.war -> tomcat11:/tmp/tomcat11/uptime.war
INFO: Deployed File uptime.war -> tomcat10:/tmp/tomcat10/uptime.war
INFO: Deployed File uptime.war -> tomcat12:/tmp/tomcat12/uptime.war
INFO: Deployed File uptime.war -> tomcat13:/tmp/tomcat13/uptime.war
INFO: Deployed File uptime.war -> tomcat14:/tmp/tomcat14/uptime.war
INFO: Deployed File uptime.war -> tomcat8:/tmp/tomcat8/uptime.war
INFO: Deployed File uptime.war -> tomcat9:/tmp/tomcat9/uptime.war
Sarting up /tmp/tomcat11/uptime.war on port 45555 on Node
PID=23148

Sarting up /tmp/tomcat12/uptime.war on port 45555 on Node
PID=23123

Sarting up /tmp/tomcat10/uptime.war on port 45555 on Node
PID=23147

Sarting up /tmp/tomcat14/uptime.war on port 45555 on Node
PID=23130

Sarting up /tmp/tomcat7/uptime.war on port 45555 on Node
PID=23175

Sarting up /tmp/tomcat13/uptime.war on port 45555 on Node
PID=23147

Sarting up /tmp/tomcat9/uptime.war on port 45555 on Node
PID=23152

Sarting up /tmp/tomcat8/uptime.war on port 45555 on Node
PID=23180

INFO: Completed Parallel Deployment
INFO: Time taken 0.400000 seconds
```
