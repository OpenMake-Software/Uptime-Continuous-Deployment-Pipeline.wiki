## Deployment failed to Uptime Integration at 09/26/2017 13:09
### Change Requests
### Commit
```
INFO: Starting deployment #957
INFO: Deploying Application "Uptime War for Tomcat" into Environment "Uptime Integration"
INFO: Deploying Component WebAppRunner
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component WebAppRunner
INFO: Removing Component WebAppRunner;1 from Server tomcat2
WARNING: Could not switch to directory "/tmp/tomcat2" to remove file "webapp-runner.jar"
INFO: Deploying Component WebAppRunner to Server tomcat2
Failed to create Target Directory "/tmp/tomcat2"<br/>
INFO: Removing Component WebAppRunner;1 from Server tomcat3
WARNING: Could not switch to directory "/tmp/tomcat3" to remove file "webapp-runner.jar"
INFO: Deploying Component WebAppRunner to Server tomcat3
Failed to create Target Directory "/tmp/tomcat3"<br/>
INFO: Removing Component WebAppRunner;1 from Server tomcat4
WARNING: Could not switch to directory "/tmp/tomcat4" to remove file "webapp-runner.jar"
INFO: Deploying Component WebAppRunner to Server tomcat4
Failed to create Target Directory "/tmp/tomcat4"<br/>
INFO: Removing Component WebAppRunner;1 from Server tomcat1
WARNING: Could not switch to directory "/tmp/tomcat1" to remove file "webapp-runner.jar"
INFO: Deploying Component WebAppRunner to Server tomcat1
Failed to create Target Directory "/tmp/tomcat1"<br/>
Exception at line 0: dmtransfer did not execute successfully<br/>
Stacktrace:<br/>    server tomcat2<br/>    dropzone 3<br/>    deploy <br/>    component WebAppRunner<br/>    application Uptime War for Tomcat<br/>    avloop<br/>    application Uptime War for Tomcat<br/>    environment Uptime Integration<br/>    global<br/>
INFO: Time taken 0.140000 seconds
```
