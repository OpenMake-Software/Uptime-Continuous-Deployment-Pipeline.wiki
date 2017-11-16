## Deployment failed to Uptime Testing at 11/15/2017 12:21
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
```
INFO: Starting deployment #1438
INFO: Deploying Application "Uptime War for Tomcat;10" into Environment "Uptime Testing"
INFO: Starting Parallel Deployment of Component ansible_java_openjdk_jdk_andrewrothstein
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc3.gotdns.com' ... <br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc5.gotdns.com' ... <br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc4.gotdns.com' ... <br/>
SSH Key is already configured<br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc6.gotdns.com' ... <br/>
SSH Key is already configured<br/>
SSH Key is already configured<br/>
SSH Key is already configured<br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
# tc3.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc3.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc4.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc4.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc5.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc5.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/888.yml -i tc3.gotdns.com,<br/>
ansible /tmp/891.yml -i tc4.gotdns.com,<br/>
# tc6.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc6.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/889.yml -i tc5.gotdns.com,<br/>
ansible /tmp/890.yml -i tc6.gotdns.com,<br/>
<br/>PLAY [all] *********************************************************************<br/>
<br/>PLAY [all] *********************************************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
<br/>
TASK [Install python2 for Ansible] *********************************************<br/>
<br/>PLAY [all] *********************************************************************<br/>
<br/>PLAY [all] *********************************************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
ok: [tc6.gotdns.com]<br/>
<br/>TASK [Gathering Facts] *********************************************************<br/>
ok: [tc4.gotdns.com]
<br/><br/>TASK [Gathering Facts] *********************************************************<br/>
ok: [tc3.gotdns.com]<br/>
<br/>TASK [Gathering Facts] *********************************************************<br/>
ok: [tc5.gotdns.com]<br/>
<br/>TASK [Gathering Facts] *********************************************************<br/>
ok: [tc4.gotdns.com]<br/>
ok: [tc3.gotdns.com]<br/>
ok: [tc6.gotdns.com]<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
ok: [tc4.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)
ok: [tc3.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)<br/>
<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
ok: [tc5.gotdns.com]<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
ok: [tc6.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
ok: [tc5.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)
<br/><br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
changed: [tc6.gotdns.com] => (item=java-1.8.0-openjdk-devel)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc5.gotdns.com] => (item=java-1.8.0-openjdk-devel)<br/>
changed: [tc3.gotdns.com] => (item=java-1.8.0-openjdk-devel)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc4.gotdns.com] => (item=java-1.8.0-openjdk-devel)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc6.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>tc6.gotdns.com             : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
INFO: Return code is 0
changed: [tc3.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>tc3.gotdns.com             : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
changed: [tc5.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>tc5.gotdns.com             : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
INFO: Return code is 0
INFO: Return code is 0
changed: [tc4.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>tc4.gotdns.com             : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
INFO: Return code is 0
INFO: Completed Parallel Deployment
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/9/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Tomcat-WebAppRunner;1
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat3
INFO: Deployed File webapp-runner.jar -> tomcat3:/tmp/tomcat3/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat4
INFO: Deployed File webapp-runner.jar -> tomcat4:/tmp/tomcat4/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat6
INFO: Deployed File webapp-runner.jar -> tomcat6:/tmp/tomcat6/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat5
INFO: Deployed File webapp-runner.jar -> tomcat5:/tmp/tomcat5/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;10
INFO: Checked out /job//Uptime War/57/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component Uptime;10
INFO: Removing Component Uptime;11 from Server tomcat4
INFO: Removing Component Uptime;11 from Server tomcat6
INFO: Removing Component Uptime;11 from Server tomcat3
INFO: Removing Component Uptime;11 from Server tomcat5
WARNING: Could not switch to directory "/tmp/tomcat5" to remove file "uptime.war"
INFO: Removed file /tmp/tomcat6/uptime.war
INFO: Removed file /tmp/tomcat4/uptime.war
INFO: Removed file /tmp/tomcat5/uptime.war
INFO: Deploying Component Uptime;10 to Server tomcat5
INFO: Deploying Component Uptime;10 to Server tomcat4
INFO: Deploying Component Uptime;10 to Server tomcat3
INFO: Deploying Component Uptime;10 to Server tomcat6
INFO: Deployed File uptime.war -> tomcat4:/tmp/tomcat4/uptime.war
Failed to create Target Directory "/tmp/tomcat5"<br/>
INFO: Deployed File uptime.war -> tomcat3:/tmp/tomcat3/uptime.war
INFO: Deployed File uptime.war -> tomcat6:/tmp/tomcat6/uptime.war
Exception at line 0: dmtransfer did not execute successfully<br/>
Stacktrace:<br/> server tomcat5<br/> dropzone 9<br/> deploy <br/> component Uptime;10<br/> application Uptime War for Tomcat;10<br/> avloop<br/> application Uptime War for Tomcat;10<br/> application Uptime War for Tomcat<br/> environment Uptime Testing<br/> global<br/>
INFO: Time taken 0.350000 seconds
```
