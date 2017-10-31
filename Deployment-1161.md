## Deployment succeeded to Uptime Testing at 10/31/2017 09:22
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1161
INFO: Deploying Application "Uptime War for Tomcat;10" into Environment "Uptime Testing"
INFO: Starting Parallel Deployment of Component ansible_apache_jpnewman
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Return code is 0
INFO: Re
INFO: Re
INFO: Return code is 0
INFO: Completed Parallel Deployment
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/8/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Tomcat-WebAppRunner;1
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat3
INFO: Deployed File webapp-runner.jar -> tomcat3:/tmp/tomcat3/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat4
INFO: Deployed File webapp-runner.jar -> tomcat4:/tmp/tomcat4/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat6
INFO: Deployed File webapp-runner.jar -> tomcat6:/tmp/tomcat6/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat5
INFO: Deployed File webapp-runner.jar -> tomcat5:/tmp/tomcat5/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;10
INFO: Checked out /job//Uptime War/57/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component Uptime;10
INFO: Deploying Component Uptime;10 to Server tomcat5
INFO: Deploying Component Uptime;10 to Server tomcat4
INFO: Deploying Component Uptime;10 to Server tomcat6
INFO: Deploying Component Uptime;10 to Server tomcat3
INFO: Deployed File uptime.war -> tomcat5:/tmp/tomcat5/uptime.war
INFO: Deployed File uptime.war -> tomcat3:/tmp/tomcat3/uptime.war
INFO: Deployed File uptime.war -> tomcat6:/tmp/tomcat6/uptime.war
INFO: Deployed File uptime.war -> tomcat4:/tmp/tomcat4/uptime.war
Sarting up /tmp/tomcat5/uptime.war on port 45555 on Node Testing-57
PID=1414

Sarting up /tmp/tomcat3/uptime.war on port 45555 on Node Testing-57
PID=1414

Sarting up /tmp/tomcat4/uptime.war on port 45555 on Node Testing-57
PID=8512

Sarting up /tmp/tomcat6/uptime.war on port 45555 on Node Testing-57
PID=1410

INFO: Completed Parallel Deployment
INFO: Time taken 0.410000 seconds
```
