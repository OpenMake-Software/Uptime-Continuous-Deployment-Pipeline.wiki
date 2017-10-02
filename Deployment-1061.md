## Deployment succeeded to Uptime Production at 09/28/2017 08:46
### Change Requests
## Change Requesti [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
## Change Requesti [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
## Change Requesti [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1061
INFO: Deploying Application "Uptime War for Tomcat;7" into Environment "Uptime Production"
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Tomcat-WebAppRunner;1
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat7
INFO: Deployed File webapp-runner.jar -> tomcat7:/tmp/tomcat7/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat14
INFO: Deployed File webapp-runner.jar -> tomcat14:/tmp/tomcat14/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat8
INFO: Deployed File webapp-runner.jar -> tomcat8:/tmp/tomcat8/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat10
INFO: Deployed File webapp-runner.jar -> tomcat10:/tmp/tomcat10/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat13
INFO: Deployed File webapp-runner.jar -> tomcat13:/tmp/tomcat13/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat9
INFO: Deployed File webapp-runner.jar -> tomcat9:/tmp/tomcat9/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat11
INFO: Deployed File webapp-runner.jar -> tomcat11:/tmp/tomcat11/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat12
INFO: Deployed File webapp-runner.jar -> tomcat12:/tmp/tomcat12/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;7
INFO: Checked out /job//Uptime War/53/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Uptime;7
INFO: Removing Component Uptime;6 from Server tomcat7
INFO: Removed file /tmp/tomcat7/uptime.war
Shutting down /tmp/tomcat7/webapp-runner.jar on port 45555 on Node Production-53

INFO: Deploying Component Uptime;7 to Server tomcat7
INFO: Deployed File uptime.war -> tomcat7:/tmp/tomcat7/uptime.war
Sarting up /tmp/tomcat7/uptime.war on port 45555 on Node Production-53
PID=28593

INFO: Removing Component Uptime;6 from Server tomcat14
INFO: Removed file /tmp/tomcat14/uptime.war
Shutting down /tmp/tomcat14/webapp-runner.jar on port 45555 on Node Production-53

INFO: Deploying Component Uptime;7 to Server tomcat14
INFO: Deployed File uptime.war -> tomcat14:/tmp/tomcat14/uptime.war
Sarting up /tmp/tomcat14/uptime.war on port 45555 on Node Production-53
PID=28142

INFO: Removing Component Uptime;6 from Server tomcat8
INFO: Removed file /tmp/tomcat8/uptime.war
Shutting down /tmp/tomcat8/webapp-runner.jar on port 45555 on Node Production-53

INFO: Deploying Component Uptime;7 to Server tomcat8
INFO: Deployed File uptime.war -> tomcat8:/tmp/tomcat8/uptime.war
Sarting up /tmp/tomcat8/uptime.war on port 45555 on Node Production-53
PID=28119

INFO: Removing Component Uptime;6 from Server tomcat10
INFO: Removed file /tmp/tomcat10/uptime.war
Shutting down /tmp/tomcat10/webapp-runner.jar on port 45555 on Node Production-53

INFO: Deploying Component Uptime;7 to Server tomcat10
INFO: Deployed File uptime.war -> tomcat10:/tmp/tomcat10/uptime.war
Sarting up /tmp/tomcat10/uptime.war on port 45555 on Node Production-53
PID=28416

INFO: Removing Component Uptime;6 from Server tomcat13
INFO: Removed file /tmp/tomcat13/uptime.war
Shutting down /tmp/tomcat13/webapp-runner.jar on port 45555 on Node Production-53

INFO: Deploying Component Uptime;7 to Server tomcat13
INFO: Deployed File uptime.war -> tomcat13:/tmp/tomcat13/uptime.war
Sarting up /tmp/tomcat13/uptime.war on port 45555 on Node Production-53
PID=27751

INFO: Removing Component Uptime;6 from Server tomcat9
INFO: Removed file /tmp/tomcat9/uptime.war
Shutting down /tmp/tomcat9/webapp-runner.jar on port 45555 on Node Production-53

INFO: Deploying Component Uptime;7 to Server tomcat9
INFO: Deployed File uptime.war -> tomcat9:/tmp/tomcat9/uptime.war
Sarting up /tmp/tomcat9/uptime.war on port 45555 on Node Production-53
PID=27974

INFO: Removing Component Uptime;6 from Server tomcat11
INFO: Removed file /tmp/tomcat11/uptime.war
Shutting down /tmp/tomcat11/webapp-runner.jar on port 45555 on Node Production-53

INFO: Deploying Component Uptime;7 to Server tomcat11
INFO: Deployed File uptime.war -> tomcat11:/tmp/tomcat11/uptime.war
Sarting up /tmp/tomcat11/uptime.war on port 45555 on Node Production-53
PID=28087

INFO: Removing Component Uptime;6 from Server tomcat12
INFO: Removed file /tmp/tomcat12/uptime.war
Shutting down /tmp/tomcat12/webapp-runner.jar on port 45555 on Node Production-53

INFO: Deploying Component Uptime;7 to Server tomcat12
INFO: Deployed File uptime.war -> tomcat12:/tmp/tomcat12/uptime.war
Sarting up /tmp/tomcat12/uptime.war on port 45555 on Node Production-53
PID=28247

INFO: Completed Parallel Deployment
INFO: Time taken 0.380000 seconds
```
