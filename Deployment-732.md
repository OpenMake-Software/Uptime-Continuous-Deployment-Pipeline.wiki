## Deployment succeeded to AWS Dev at 06/21/2017 15:36
### Change Requests
### Commit
```
INFO: Starting deployment #732
INFO: Deploying Application "Uptime War for Tomcat" into Environment "AWS Dev"
WARNING: component 1742 'Uptime Install' is not associated with any servers
INFO: Deploying Component Uptime Install
INFO: Checked out /job//Uptime War/16/artifact/appspec.yml;0
INFO: Item "Uptime CodeDeploy Install App Spec": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Uptime
INFO: Checked out /job//Uptime War/16/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Uptime to Server AWS Dev
INFO: Deployed File uptime.war -> AWS Dev:/tmp/aws\uptime.war
    zip warning: name not matched: *<br/><br/>zip error: Nothing to do! (uptime.war.zip)<br/>
Completed 147.3 KiB/147.3 KiB (143.5 KiB/s) with 1 file(s) remaining
upload: ../aws/uptime.war to s3://s3-storage/uptime.war             <br/>
{<br/>    "deploymentId": "d-X15FVA83N"<br/>}<br/>
INFO: Time taken 0.080000 seconds
```
