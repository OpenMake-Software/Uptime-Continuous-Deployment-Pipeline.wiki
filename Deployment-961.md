## Deployment failed to Uptime Dev at 09/26/2017 13:43
### Change Requests
### Commit
```
INFO: Starting deployment #961
INFO: Deploying Application "Uptime War for Tomcat" into Environment "Uptime Dev"
INFO: Deploying Component WebAppRunner
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Removing Component WebAppRunner;1 from Server tomcat-dev
WARNING: Could not switch to directory "/tmp/tomcat-dev" to remove file "webapp-runner.jar"
INFO: Deploying Component WebAppRunner to Server tomcat-dev
Failed to create Target Directory "/tmp/tomcat-dev"<br/>
Exception at line 0: dmtransfer did not execute successfully<br/>
Stacktrace:<br/>    server tomcat-dev<br/>    dropzone 1<br/>    deploy <br/>    component WebAppRunner<br/>    application Uptime War for Tomcat<br/>    avloop<br/>    application Uptime War for Tomcat<br/>    environment Uptime Dev<br/>    global<br/>
INFO: Time taken 0.070000 seconds
```
