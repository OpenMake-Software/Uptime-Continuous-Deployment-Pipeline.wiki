## Deployment succeeded to Uptime Production at 11/16/2017 20:40
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1482
INFO: Deploying Application "Uptime War for Tomcat;12" into Environment "Uptime Production"
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat7'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat14'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat8'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat10'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat13'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat9'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat11'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat12'
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/9/artifact/webapp-runner.jar;0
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
INFO: Deploying Component Uptime;11
INFO: Checked out /job//Uptime War/59/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Uptime;11
Shutting down
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat7/webapp-runner.jar

INFO: Deploying Component Uptime;11 to Server tomcat7
INFO: Deployed File uptime.war -> tomcat7:/tmp/tomcat7/uptime.war
Starting Up
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat7/uptime.war
PID=23348

Shutting down
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat14/webapp-runner.jar

INFO: Deploying Component Uptime;11 to Server tomcat14
INFO: Deployed File uptime.war -> tomcat14:/tmp/tomcat14/uptime.war
Starting Up
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat14/uptime.war
PID=13550

Shutting down
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat8/webapp-runner.jar

INFO: Deploying Component Uptime;11 to Server tomcat8
INFO: Deployed File uptime.war -> tomcat8:/tmp/tomcat8/uptime.war
Starting Up
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat8/uptime.war
PID=13832

Shutting down
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat10/webapp-runner.jar

INFO: Deploying Component Uptime;11 to Server tomcat10
INFO: Deployed File uptime.war -> tomcat10:/tmp/tomcat10/uptime.war
Starting Up
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat10/uptime.war
PID=15599

Shutting down
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat13/webapp-runner.jar

INFO: Deploying Component Uptime;11 to Server tomcat13
INFO: Deployed File uptime.war -> tomcat13:/tmp/tomcat13/uptime.war
Starting Up
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat13/uptime.war
PID=13059

Shutting down
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat9/webapp-runner.jar

INFO: Deploying Component Uptime;11 to Server tomcat9
INFO: Deployed File uptime.war -> tomcat9:/tmp/tomcat9/uptime.war
Starting Up
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat9/uptime.war
PID=13796

Shutting down
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat11/webapp-runner.jar

INFO: Deploying Component Uptime;11 to Server tomcat11
INFO: Deployed File uptime.war -> tomcat11:/tmp/tomcat11/uptime.war
Starting Up
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat11/uptime.war
PID=13008

Shutting down
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat12/webapp-runner.jar

INFO: Deploying Component Uptime;11 to Server tomcat12
INFO: Deployed File uptime.war -> tomcat12:/tmp/tomcat12/uptime.war
Starting Up
java -DTCNODE=Production-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat12/uptime.war
PID=15954

INFO: Completed Parallel Deployment
INFO: Time taken 0.320000 seconds
```
