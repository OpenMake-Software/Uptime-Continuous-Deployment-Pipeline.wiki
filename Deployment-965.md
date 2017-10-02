## Deployment failed to Uptime Integration at 09/26/2017 16:42
### Change Requests
### Commit
```
INFO: Starting deployment #965
INFO: Deploying Application "Uptime War for Tomcat;2" into Environment "Uptime Integration"
INFO: Deploying Component WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component WebAppRunner;1
INFO: Deploying Component WebAppRunner;1 to Server tomcat2
INFO: Deployed File webapp-runner.jar -> tomcat2:/tmp/tomcat2/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat3
Failed to create Target Directory "/tmp/tomcat3"<br/>
INFO: Deploying Component WebAppRunner;1 to Server tomcat4
INFO: Deployed File webapp-runner.jar -> tomcat4:/tmp/tomcat4/webapp-runner.jar
INFO: Deploying Component WebAppRunner;1 to Server tomcat1
INFO: Deployed File webapp-runner.jar -> tomcat1:/tmp/tomcat1/webapp-runner.jar
Exception at line 0: dmtransfer did not execute successfully<br/>
Stacktrace:<br/>    server tomcat3<br/>    dropzone 5<br/>    deploy <br/>    component WebAppRunner;1<br/>    application Uptime War for Tomcat;2<br/>    avloop<br/>    application Uptime War for Tomcat;2<br/>    application Uptime War for Tomcat<br/>    environment Uptime Integration<br/>    global<br/>
INFO: Time taken 0.130000 seconds
```
