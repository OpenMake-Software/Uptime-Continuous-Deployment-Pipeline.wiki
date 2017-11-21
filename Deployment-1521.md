## Deployment failed to Uptime Integration at 11/21/2017 14:05
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
```
INFO: Starting deployment #1521
INFO: Deploying Application "Uptime War for Tomcat;12" into Environment "Uptime Integration"
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat2'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat1'
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/9/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Tomcat-WebAppRunner;1
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat2
Failed to create Target Directory "/tmp/tomcat2"<br/>
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat1
Failed to create Target Directory "/tmp/tomcat1"<br/>
Exception at line 0: dmtransfer did not execute successfully<br/>
Stacktrace:<br/> server tomcat2<br/> dropzone 2<br/> deploy <br/> component Tomcat-WebAppRunner;1<br/> application Uptime War for Tomcat;12<br/> avloop<br/> application Uptime War for Tomcat;12<br/> application Uptime War for Tomcat<br/> environment Uptime Integration<br/> global<br/>
INFO: Time taken 0.120000 seconds
```
