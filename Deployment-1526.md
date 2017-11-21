## Deployment failed to Uptime Testing at 11/21/2017 14:23
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
```
INFO: Starting deployment #1526
INFO: Deploying Application "Uptime War for Tomcat;12" into Environment "Uptime Testing"
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat3'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat4'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat6'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat5'
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/9/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Tomcat-WebAppRunner;1
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat3
Failed to create Target Directory "/tmp/tomcat3"<br/>
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat4
Failed to create Target Directory "/tmp/tomcat4"<br/>
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat6
Failed to create Target Directory "/tmp/tomcat6"<br/>
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat5
Failed to create Target Directory "/tmp/tomcat5"<br/>
Exception at line 0: dmtransfer did not execute successfully<br/>
Stacktrace:<br/> server tomcat3<br/> dropzone 2<br/> deploy <br/> component Tomcat-WebAppRunner;1<br/> application Uptime War for Tomcat;12<br/> avloop<br/> application Uptime War for Tomcat;12<br/> application Uptime War for Tomcat<br/> environment Uptime Testing<br/> global<br/>
INFO: Time taken 0.070000 seconds
```
