## Deployment failed to Uptime Integration at 09/22/2017 11:36
### Change Requests
### Commit
```
INFO: Starting deployment #940
INFO: Deploying Application "Uptime War for Tomcat;1" into Environment "Uptime Integration"
INFO: Deploying Component WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component WebAppRunner;1
INFO: Deploying Component WebAppRunner;1 to Server tomcat4
INFO: Deploying Component WebAppRunner;1 to Server tomcat2
INFO: Deploying Component WebAppRunner;1 to Server tomcat1
Failed to create Target Directory "/tmp/tomcat2"<br/>
INFO: Deploying Component WebAppRunner;1 to Server tomcat3
Failed to create Target Directory "/tmp/tomcat1"<br/>
INFO: Deployed File webapp-runner.jar -> tomcat4:/tmp/tomcat4/webapp-runner.jar
INFO: Deployed File webapp-runner.jar -> tomcat3:/tmp/tomcat3/webapp-runner.jar
Exception at line 0: dmtransfer did not execute successfully<br/>
Stacktrace:<br/>    server tomcat2<br/>    dropzone 1<br/>    deploy <br/>    component WebAppRunner;1<br/>    application Uptime War for Tomcat;1<br/>    avloop<br/>    application Uptime War for Tomcat;1<br/>    application Uptime War for Tomcat<br/>    environment Uptime Integration<br/>    global<br/>
INFO: Time taken 0.250000 seconds
```
