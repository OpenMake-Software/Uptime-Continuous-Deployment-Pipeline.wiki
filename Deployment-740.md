## Deployment succeeded to AWS Dev at 06/22/2017 09:03
### Change Requests
### Commit
```
INFO: Starting deployment #740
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
DIR=/tmp/aws<br/>
/tmp/aws<br/>  adding: appspec.yml (deflated 12%)<br/>  adding: uptime.war
 (deflated 2%)<br/>  adding: u.zip
 (stored 0%)<br/>
Completed 147.3 KiB/147.3 KiB (133.0 KiB/s) with 1 file(s) remaining
upload: ../aws/uptime.war to s3://s3-storage/uptime.war             <br/>
{<br/>    "deploymentId": "d-K69CYLQ3N"<br/>}<br/>
INFO: Time taken 0.090000 seconds
```
