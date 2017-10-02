## Deployment failed to AWS Dev at 06/21/2017 14:52
### Change Requests
### Commit
```
INFO: Starting deployment #724
INFO: Deploying Application "Uptime War for Tomcat" into Environment "AWS Dev"
INFO: Deploying Component Uptime
INFO: Checked out /job//Uptime War/12/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Uptime to Server AWS Dev
INFO: Deployed File uptime.war -> AWS Dev:/tmp/aws\uptime.war
Exception at line 4 of "action89402.dm":   set S3Loc = bucket>>>=<<<$S3Bucket,bundletype=zip,key=${server.basename(${dep.files[0]})};<br/>syntax error, unexpected '=', expecting '('<br/>
INFO: Time taken 0.050000 seconds
```
