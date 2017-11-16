## Deployment succeeded to Uptime Dev at 11/16/2017 09:53
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1470
INFO: Deploying Application "Uptime War for Tomcat;12" into Environment "Uptime Dev"
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat-dev'
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/9/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat-dev
INFO: Deployed File webapp-runner.jar -> tomcat-dev:/tmp/tomcat-dev/webapp-runner.jar
INFO: Deploying Component Uptime;11
INFO: Checked out /job//Uptime War/59/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
Shutting down
java -DTCNODE=Dev-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat-dev/webapp-runner.jar

INFO: Deploying Component Uptime;11 to Server tomcat-dev
INFO: Deployed File uptime.war -> tomcat-dev:/tmp/tomcat-dev/uptime.war
Starting Up
java -DTCNODE=Dev-59 -jar webapp-runner.jar --port 45555 /tmp/tomcat-dev/uptime.war
PID=13374

INFO: Time taken 0.340000 seconds
```
