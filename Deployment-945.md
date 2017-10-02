## Deployment failed to Uptime Integration at 09/22/2017 12:08
### Change Requests
### Commit
```
INFO: Starting deployment #945
INFO: Deploying Application "Uptime War for Tomcat;1" into Environment "Uptime Integration"
INFO: Deploying Component WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component WebAppRunner;1
INFO: Deploying Component WebAppRunner;1 to Server tomcat3
INFO: Deploying Component WebAppRunner;1 to Server tomcat4
INFO: Deploying Component WebAppRunner;1 to Server tomcat1
INFO: Deploying Component WebAppRunner;1 to Server tomcat2
Failed to create Target Directory "/tmp/tomcat3"<br/>
INFO: Deployed File webapp-runner.jar -> tomcat4:/tmp/tomcat4/webapp-runner.jar
INFO: Deployed File webapp-runner.jar -> tomcat1:/tmp/tomcat1/webapp-runner.jar
INFO: Deployed File webapp-runner.jar -> tomcat2:/tmp/tomcat2/webapp-runner.jar
Exception at line 0: dmtransfer did not execute successfully<br/>
Stacktrace:<br/>    server tomcat3<br/>    dropzone 3<br/>    deploy <br/>    component WebAppRunner;1<br/>    application Uptime War for Tomcat;1<br/>    avloop<br/>    application Uptime War for Tomcat;1<br/>    application Uptime War for Tomcat<br/>    environment Uptime Integration<br/>    global<br/>
INFO: Time taken 0.130000 seconds
```
