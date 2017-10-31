## Deployment failed to Uptime Dev at 10/31/2017 08:56
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
```
INFO: Starting deployment #1158
INFO: Deploying Application "Uptime War for Tomcat;10" into Environment "Uptime Dev"
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/8/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat-dev
Failed to create Target Directory "/tmp/tomcat-dev"<br/>
Exception at line 0: dmtransfer did not execute successfully<br/>
Stacktrace:<br/>    server tomcat-dev<br/>    dropzone 1<br/>    deploy <br/>    component Tomcat-WebAppRunner;1<br/>    application Uptime War for Tomcat;10<br/>    avloop<br/>    application Uptime War for Tomcat;10<br/>    application Uptime War for Tomcat<br/>    environment Uptime Dev<br/>    global<br/>
INFO: Time taken 0.100000 seconds
```
