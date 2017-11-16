## Deployment succeeded to Uptime Integration at 11/15/2017 19:31
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1453
INFO: Deploying Application "Uptime War for Tomcat;11" into Environment "Uptime Integration"
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat2'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat1'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat2'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat1'
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/9/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Tomcat-WebAppRunner;1
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat2
INFO: Deployed File webapp-runner.jar -> tomcat2:/tmp/tomcat2/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat1
INFO: Deployed File webapp-runner.jar -> tomcat1:/tmp/tomcat1/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;11
INFO: Checked out /job//Uptime War/59/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component Uptime;11
INFO: Removing Component Uptime;10 from Server tomcat2
INFO: Removing Component Uptime;10 from Server tomcat1
WARNING: Could not switch to directory "/tmp/tomcat1" to remove file "uptime.war"
WARNING: Could not switch to directory "/tmp/tomcat2" to remove file "uptime.war"
Shutting down
java -DTCNODE=Integration-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat1/webapp-runner.jar

INFO: Deploying Component Uptime;11 to Server tomcat1
Shutting down
java -DTCNODE=Integration-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat2/webapp-runner.jar

INFO: Deploying Component Uptime;11 to Server tomcat2
INFO: Deployed File uptime.war -> tomcat1:/tmp/tomcat1/uptime.war
INFO: Deployed File uptime.war -> tomcat2:/tmp/tomcat2/uptime.war
Starting Up
java -DTCNODE=Integration-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat1/uptime.war
PID=19626

Starting Up
java -DTCNODE=Integration-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat2/uptime.war
PID=10150

INFO: Completed Parallel Deployment
INFO: Time taken 0.160000 seconds
```
