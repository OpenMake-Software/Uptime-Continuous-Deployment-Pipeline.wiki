```
INFO: Starting deployment #929
INFO: Deploying Application "Uptime War for Tomcat" into Environment "Redhat-local"
INFO: Deploying Component WebAppRunner
INFO: Checked out /job//WebApp-Runner/3/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component WebAppRunner
INFO: Deploying Component WebAppRunner to Server tomcat1
INFO: Deployed File webapp-runner.jar -> tomcat1:/tmp/tomcat1/webapp-runner.jar
INFO: Deploying Component WebAppRunner to Server tomcat4
INFO: Deployed File webapp-runner.jar -> tomcat4:/tmp/tomcat4/webapp-runner.jar
INFO: Deploying Component WebAppRunner to Server tomcat2
INFO: Deployed File webapp-runner.jar -> tomcat2:/tmp/tomcat2/webapp-runner.jar
INFO: Deploying Component WebAppRunner to Server tomcat3
INFO: Deployed File webapp-runner.jar -> tomcat3:/tmp/tomcat3/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime
INFO: Checked out /job//Uptime War/26/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Uptime
Shutting down /tmp/tomcat1/uptime.war on port 5151<BR/>
INFO: Deploying Component Uptime to Server tomcat1
INFO: Deployed File uptime.war -> tomcat1:/tmp/tomcat1/uptime.war
Sarting up /tmp/tomcat1/uptime.war on port 5151<BR/>PID=8083<BR/>
INFO: Deploying Component Uptime to Server tomcat4
INFO: Deployed File uptime.war -> tomcat4:/tmp/tomcat4/uptime.war
Sarting up /tmp/tomcat4/uptime.war on port 5454<BR/>PID=8304<BR/>
INFO: Deploying Component Uptime to Server tomcat2
INFO: Deployed File uptime.war -> tomcat2:/tmp/tomcat2/uptime.war
Sarting up /tmp/tomcat2/uptime.war on port 5252<BR/>PID=8524<BR/>
INFO: Deploying Component Uptime to Server tomcat3
INFO: Deployed File uptime.war -> tomcat3:/tmp/tomcat3/uptime.war
Sarting up /tmp/tomcat3/uptime.war on port 5353<BR/>PID=8752<BR/>
INFO: Completed Parallel Deployment
INFO: Time taken 0.180000 seconds
```
