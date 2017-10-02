## Deployment failed to AWS Dev at 06/21/2017 16:13
### Change Requests
### Commit
```
INFO: Starting deployment #735
INFO: Deploying Application "Uptime War for Tomcat" into Environment "AWS Dev"
INFO: Deploying Component Uptime Install
INFO: Checked out /job//Uptime War/18/artifact/appspec.yml;0
INFO: Item "Uptime CodeDeploy Install App Spec": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Uptime Install to Server AWS Dev
INFO: Deployed File appspec.yml -> AWS Dev:/tmp/aws\appspec.yml
INFO: Deploying Component Uptime
INFO: Checked out /job//Uptime War/18/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Uptime to Server AWS Dev
INFO: Deployed File uptime.war -> AWS Dev:/tmp/aws\uptime.war
Exception at line 5 of "action89402.dm": Required arg 'WorkDir' must be specified for action 'Bundle4CodeDeploy'<br/>
Stacktrace:<br/>    action CodeDelpoyAction at line 5 of "action89402.dm"<br/>    server AWS Dev<br/>    dropzone 2<br/>    deploy <br/>    component Uptime<br/>    application Uptime War for Tomcat<br/>    avloop<br/>    application Uptime War for Tomcat<br/>    environment AWS Dev<br/>    global<br/>
INFO: Time taken 0.080000 seconds
```
