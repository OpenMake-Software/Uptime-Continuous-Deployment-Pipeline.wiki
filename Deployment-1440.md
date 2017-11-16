## Deployment succeeded to Uptime Integration at 11/15/2017 12:35
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1440
INFO: Deploying Application "Uptime War for Tomcat;10" into Environment "Uptime Integration"
INFO: Starting Parallel Deployment of Component ansible_java_openjdk_jdk_andrewrothstein
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc1.gotdns.com' ... <br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc2.gotdns.com' ... <br/>
# tc1.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
# tc2.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
no hostkey alg<br/># tc1.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
no hostkey alg<br/>
# tc2.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
# tc2.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc2.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/5685.yml -i tc2.gotdns.com,<br/>
ansible /tmp/5684.yml -i tc1.gotdns.com,<br/>
# tc1.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc1.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
<br/>PLAY [all] *********************************************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
<br/>PLAY [all] *********************************************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
ok: [tc2.gotdns.com]<br/>
<br/>TASK [Gathering Facts] *********************************************************<br/>
ok: [tc1.gotdns.com]<br/>
<br/>TASK [Gathering Facts] *********************************************************<br/>
ok: [tc2.gotdns.com]<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
ok: [tc2.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
ok: [tc1.gotdns.com]<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
ok: [tc1.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)
<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
changed: [tc2.gotdns.com] => (item=java-1.8.0-openjdk-devel)
<br/><br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc1.gotdns.com] => (item=java-1.8.0-openjdk-devel)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc2.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>tc2.gotdns.com             : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
changed: [tc1.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>
INFO: Return code is 0
tc1.gotd
INFO: Return code is 0
INFO: Completed Parallel Deployment
INFO: Starting Parallel Deployment of Component ansible_java_openjdk_jdk_andrewrothstein
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat1'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat2'
INFO: Completed Parallel Deployment
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/9/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Tomcat-WebAppRunner;1
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat2
INFO: Deployed File webapp-runner.jar -> tomcat2:/tmp/tomcat2/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat1
INFO: Deployed File webapp-runner.jar -> tomcat1:/tmp/tomcat1/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;10
INFO: Checked out /job//Uptime War/57/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component Uptime;10
INFO: Removing Component Uptime;11 from Server tomcat1
INFO: Removing Component Uptime;11 from Server tomcat2
INFO: Removed file /tmp/tomcat1/uptime.war
INFO: Removed file /tmp/tomcat2/uptime.war
INFO: Deploying Component Uptime;10 to Server tomcat1
INFO: Deploying Component Uptime;10 to Server tomcat2
INFO: Deployed File uptime.war -> tomcat1:/tmp/tomcat1/uptime.war
INFO: Deployed File uptime.war -> tomcat2:/tmp/tomcat2/uptime.war
Starting Up
java -DTCNODE=Integration-57 -jar webapp-runner.jar --port 45555 /tmp/tomcat1/uptime.war
PID=9034

Starting Up
java -DTCNODE=Integration-57 -jar webapp-runner.jar --port 45555 /tmp/tomcat2/uptime.war
PID=9030

INFO: Completed Parallel Deployment
INFO: Time taken 0.280000 seconds
```
