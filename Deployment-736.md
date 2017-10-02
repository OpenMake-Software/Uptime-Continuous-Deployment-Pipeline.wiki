## Deployment succeeded to AWS Dev at 06/21/2017 16:15
### Change Requests
### Commit
```
INFO: Starting deployment #736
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
/opt/deployhub/engine/scripts/zipcd.sh: line 2: cd: .dirname: No such file or directory<br/>
    zip warning: name not matched: "*"<br/><br/>zip error: Nothing to do! (uptime.war.zip)<br/>
Completed 147.3 KiB/147.3 KiB (131.0 KiB/s) with 1 file(s) remaining
upload: ../aws/uptime.war to s3://s3-storage/uptime.war             <br/>
{<br/>    "deploymentId": "d-DXC9AEF3N"<br/>}<br/>
INFO: Time taken 0.080000 seconds
```
