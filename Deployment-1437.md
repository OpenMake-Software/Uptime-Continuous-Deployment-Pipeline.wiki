## Deployment succeeded to Uptime Dev at 11/15/2017 12:18
### Change Requests
### Commit
```
INFO: Starting deployment #1437
INFO: Deploying Application "Uptime War for Tomcat;1" into Environment "Uptime Dev"
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc-dev.gotdns.com' ... <br/>
SSH Key is already configured<br/>
- downloading role 'java-openjdk-jdk', owned by andrewrothstein<br/>
- downloading role from https://github.com/andrewrothstein/ansible-java-openjdk-jdk/archive/v1.0.0.tar.gz<br/>
- extracting andrewrothstein.java-openjdk-jdk to /etc/ansible/roles/andrewrothstein.java-openjdk-jdk<br/>
- andrewrothstein.java-openjdk-jdk (v1.0.0) was installed successfully<br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
# tc-dev.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc-dev.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/32455.yml -i tc-dev.gotdns.com,<br/>
<br/>PLAY [all] *********************************************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
ok: [tc-dev.gotdns.com]<br/>
<br/>TASK [Gathering Facts] *********************************************************<br/>
ok: [tc-dev.gotdns.com]
<br/><br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
ok: [tc-dev.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
changed: [tc-dev.gotdns.com] => (item=java-1.8.0-openjdk-devel)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc-dev.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>tc-dev.gotdns.com          : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
INFO: Return code is 0
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/9/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat-dev
INFO: Deployed File webapp-runner.jar -> tomcat-dev:/tmp/tomcat-dev/webapp-runner.jar
INFO: Deploying Component Uptime;1
INFO: Checked out /job//Uptime War/31/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Removing Component Uptime;4 from Server tomcat-dev
INFO: Removed file /tmp/tomcat-dev/uptime.war
INFO: Deploying Component Uptime;1 to Server tomcat-dev
INFO: Deployed File uptime.war -> tomcat-dev:/tmp/tomcat-dev/uptime.war
Starting Up
java -DTCNODE=Dev-31 -jar webapp-runner.jar --port 45555 /tmp/tomcat-dev/uptime.war
PID=9414

INFO: Time taken 0.180000 seconds
```
