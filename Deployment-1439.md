## Deployment succeeded to Uptime Testing at 11/15/2017 12:26
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1439
INFO: Deploying Application "Uptime War for Tomcat;10" into Environment "Uptime Testing"
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat3'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat4'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat6'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat5'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat3'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat4'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat6'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat5'
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/9/artifact/webapp-runner.jar;0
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
INFO: Removing Component Uptime;11 from Server tomcat5
WARNING: Could not switch to directory "/tmp/tomcat5" to remove file "uptime.war"
INFO: Deploying Component Uptime;10 to Server tomcat4
INFO: Deploying Component Uptime;10 to Server tomcat3
INFO: Deploying Component Uptime;10 to Server tomcat6
INFO: Deploying Component Uptime;10 to Server tomcat5
INFO: Deployed File uptime.war -> tomcat4:/tmp/tomcat4/uptime.war
INFO: Deployed File uptime.war -> tomcat3:/tmp/tomcat3/uptime.war
INFO: Deployed File uptime.war -> tomcat6:/tmp/tomcat6/uptime.war
INFO: Deployed File uptime.war -> tomcat5:/tmp/tomcat5/uptime.war
Starting Up
java -DTCNODE=Testing-57 -jar webapp-runner.jar --port 45555 /tmp/tomcat4/uptime.war
PID=9076

Starting Up
java -DTCNODE=Testing-57 -jar webapp-runner.jar --port 45555 /tmp/tomcat3/uptime.war
PID=9086

Starting Up
java -DTCNODE=Testing-57 -jar webapp-runner.jar --port 45555 /tmp/tomcat6/uptime.war
PID=9107

Starting Up
java -DTCNODE=Testing-57 -jar webapp-runner.jar --port 45555 /tmp/tomcat5/uptime.war
PID=9170

INFO: Completed Parallel Deployment
INFO: Time taken 0.390000 seconds
```
