## Deployment succeeded to AWS Dev at 06/23/2017 12:54
### Change Requests
### Commit
```
INFO: Starting deployment #753
INFO: Deploying Application "Uptime War for Tomcat" into Environment "AWS Dev"
INFO: Deploying Component Uptime Install
INFO: Checked out /job//Uptime War/20/artifact/appspec.yml;0
INFO: Item "Uptime CodeDeploy Install App Spec": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Uptime Install to Server AWS Dev
INFO: Deployed File appspec.yml -> AWS Dev:/tmp/aws\appspec.yml
INFO: Deploying Component Uptime
INFO: Checked out /job//Uptime War/20/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Uptime to Server AWS Dev
INFO: Deployed File uptime.war -> AWS Dev:/tmp/aws\uptime.war
/tmp/aws<br/>
updating: appspec.yml
 (deflated 12%)<br/>updating: uptime.war
 (deflated 2%)<br/>
Completed 145.4 KiB/145.4 KiB (129.6 KiB/s) with 1 file(s) remaining
upload: ../aws/uptime.war.zip to s3://s3-storage/uptime.war.zip     <br/>
{<br/>    "deploymentId": "d-TL3TTYL4N"<br/>}<br/>
INFO: Time taken 0.060000 seconds
```
