## Deployment succeeded to Uptime Production at 11/15/2017 12:38
### Change Requests
* Change Request [#2](https://github.com/OpenMake-Software/DeployHub-Pro/issues/2)
* Change Request [#3](https://github.com/OpenMake-Software/DeployHub-Pro/issues/3)
* Change Request [#4](https://github.com/OpenMake-Software/DeployHub-Pro/issues/4)
### Commit
```
INFO: Starting deployment #1441
INFO: Deploying Application "Uptime War for Tomcat;10" into Environment "Uptime Production"
INFO: Starting Parallel Deployment of Component ansible_java_openjdk_jdk_andrewrothstein
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
INFO: Deploying Component ansible_java_openjdk_jdk_andrewrothstein using Custom Action ansible_java_openjdk_jdk_andrewrothstein_action
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc8.gotdns.com' ... <br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc10.gotdns.com' ... <br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc11.gotdns.com' ... <br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc14.gotdns.com' ... <br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc9.gotdns.com' ... <br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc7.gotdns.com' ... <br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc13.gotdns.com' ... <br/>
Executing Ansible role 'andrewrothstein.java-openjdk-jdk' against server 'tc12.gotdns.com' ... <br/>
# tc8.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
# tc11.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
# tc10.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
# tc9.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
# tc14.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
# tc7.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
# tc13.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
# tc12.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
no hostkey alg<br/># tc8.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
no hostkey alg<br/># tc11.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
no hostkey alg<br/># tc10.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
no hostkey alg<br/># tc9.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
no hostkey alg<br/># tc14.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
no hostkey alg<br/># tc7.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
no hostkey alg<br/># tc13.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
no hostkey alg<br/># tc12.gotdns.com SSH-2.0-OpenSSH_7.4<br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
 [WARNING]: - andrewrothstein.java-openjdk-jdk (v1.0.0) is already installed -<br/>use --force to change version to unspecified<br/><br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_ver: 8<br/>    java_minor_ver: 0<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: andrewrothstein.java-openjdk-jdk }<br/>
# tc14.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc14.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc7.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc7.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc13.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc13.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/6851.yml -i tc7.gotdns.com,<br/>
# tc12.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc12.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/6856.yml -i tc14.gotdns.com,<br/>
# tc11.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc11.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc10.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc10.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc9.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc9.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/6854.yml -i tc13.gotdns.com,<br/>
# tc8.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc8.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/6852.yml -i tc12.gotdns.com,<br/>
ansible /tmp/6849.yml -i tc11.gotdns.com,<br/>
ansible /tmp/6848.yml -i tc10.gotdns.com,<br/>
ansible /tmp/6850.yml -i tc9.gotdns.com,<br/>
ansible /tmp/6847.yml -i tc8.gotdns.com,<br/>
<br/>
<br/>
<br/>PLAY [all] *********************************************************************<br/>
PLAY [all] *********************************************************************<br/><br/>TASK [Install python2 for Ansible] *********************************************<br/>
PLAY [all] *********************************************************************<br/>
<br/>
PLAY [all] *********************************************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
<br/>PLAY [all] *********************************************************************<br/>
<br/>PLAY [all] *********************************************************************<br/>
<br/>
PLAY [all] *********************************************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
<br/>
TASK [Install python2 for Ansible] *********************************************<br/>
<br/>
TASK [Install python2 for Ansible] *********************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
<br/>
PLAY [all] *********************************************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
ok: [tc14.gotdns.com]<br/>
ok: [tc7.gotdns.com]<br/>
ok: [tc13.gotdns.com]
<br/>TASK [Gathering Facts] *********************************************************<br/>
<br/>TASK [Gathering Facts] *********************************************************<br/>
<br/><br/>TASK [Gathering Facts] *********************************************************<br/>
ok: [tc9.gotdns.com]<br/>
ok: [tc10.gotdns.com]<br/>
ok: [tc8.gotdns.com]
<br/><br/>TASK [Gathering Facts] *********************************************************<br/>
<br/>TASK [Gathering Facts] *********************************************************<br/>
ok: [tc12.gotdns.com]<br/>
<br/>TASK [Gathering Facts] *********************************************************<br/>
<br/>TASK [Gathering Facts] *********************************************************<br/>
ok: [tc11.gotdns.com]
<br/><br/>TASK [Gathering Facts] *********************************************************<br/>
ok: [tc14.gotdns.com]
<br/><br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>ok: [tc14.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
ok: [tc7.gotdns.com]<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
ok: [tc7.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
ok: [tc10.gotdns.com]<br/>
ok: [tc13.gotdns.com]<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>ok: [tc10.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)<br/><br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
ok: [tc13.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)<br/><br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
ok: [tc8.gotdns.com]
<br/>
ok: [tc12.gotdns.com]
<br/>
ok: [tc11.gotdns.com]
<br/>
ok: [tc9.gotdns.com]
<br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******
<br/>
TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
<br/><br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : resolve platform specific vars] *******<br/>
ok: [tc9.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)
<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
ok: [tc8.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)
ok: [tc12.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)
<br/>
ok: [tc11.gotdns.com] => (item=/etc/ansible/roles/andrewrothstein.java-openjdk-jdk/vars/RedHat.yml)
<br/>
<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
<br/>
<br/>
TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
TASK [andrewrothstein.java-openjdk-jdk : install packges] **********************<br/>
changed: [tc14.gotdns.com] => (item=java-1.8.0-openjdk-devel)
changed: [tc7.gotdns.com] => (item=java-1.8.0-openjdk-devel)<br/>
<br/><br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc11.gotdns.com] => (item=java-1.8.0-openjdk-devel)
changed: [tc10.gotdns.com] => (item=java-1.8.0-openjdk-devel)<br/>
<br/><br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc8.gotdns.com] => (item=java-1.8.0-openjdk-devel)
<br/><br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc13.gotdns.com] => (item=java-1.8.0-openjdk-devel)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc9.gotdns.com] => (item=java-1.8.0-openjdk-devel)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc12.gotdns.com] => (item=java-1.8.0-openjdk-devel)<br/>
<br/>TASK [andrewrothstein.java-openjdk-jdk : set JAVA_HOME...] *********************<br/>
changed: [tc7.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
changed: [tc14.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>tc7.gotdns.com             : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
<br/>PLAY RECAP *********************************************************************<br/>tc14.gotdns.com            : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
INFO: Return code is 0
INFO: Return code is 0
changed: [tc11.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>tc11.gotdns.com            : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
changed: [tc10.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
INFO: Return code is 0
<br/>PLAY RECAP *********************************************************************<br/>tc10.gotdns.com            : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
changed: [tc8.gotdns.com] => (item=etc/profile.d/java.sh)
<br/><br/>PLAY RECAP *********************************************************************<br/>tc8.gotdns.com             : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
INFO: Return code is 0
INFO: Return code is 0
changed: [tc13.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>tc13.gotdns.com            : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
INFO: Return code is 0
changed: [tc9.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>tc9.gotdns.com             : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
INFO: Return code is 0
changed: [tc12.gotdns.com] => (item=etc/profile.d/java.sh)<br/>
<br/>PLAY RECAP *********************************************************************<br/>tc12.gotdns.com            : ok=5    changed=2    unreachable=0    failed=0   <br/><br/>
INFO: Return code is 0
INFO: Completed Parallel Deployment
INFO: Starting Parallel Deployment of Component ansible_java_openjdk_jdk_andrewrothstein
INFO
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat7'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat12'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat10'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat9'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat13'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat11'
INFO: Component 'ansible_java_openjdk_jdk_andrewrothstein' is already present on server 'tomcat14'
INFO: Completed Parallel Deployment
INFO: Deploying Component Tomcat-WebAppRunner;1
INFO: Checked out /job//WebApp-Runner/9/artifact/webapp-runner.jar;0
INFO: Item "WebAppRunner Jar": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Sequential Deployment of Component Tomcat-WebAppRunner;1
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat7
INFO: Deployed File webapp-runner.jar -> tomcat7:/tmp/tomcat7/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat14
INFO: Deployed File webapp-runner.jar -> tomcat14:/tmp/tomcat14/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat8
INFO: Deployed File webapp-runner.jar -> tomcat8:/tmp/tomcat8/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat10
INFO: Deployed File webapp-runner.jar -> tomcat10:/tmp/tomcat10/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat13
INFO: Deployed File webapp-runner.jar -> tomcat13:/tmp/tomcat13/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat9
INFO: Deployed File webapp-runner.jar -> tomcat9:/tmp/tomcat9/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat11
INFO: Deployed File webapp-runner.jar -> tomcat11:/tmp/tomcat11/webapp-runner.jar
INFO: Deploying Component Tomcat-WebAppRunner;1 to Server tomcat12
INFO: Deployed File webapp-runner.jar -> tomcat12:/tmp/tomcat12/webapp-runner.jar
INFO: Completed Parallel Deployment
INFO: Deploying Component Uptime;10
INFO: Checked out /job//Uptime War/57/artifact/uptime.war;0
INFO: Item "Uptime War File": Checked out 1 file(s) from repository "Global Jenkins Repo"
INFO: Starting Parallel Deployment of Component Uptime;10
INFO: Removing Component Uptime;11 from Server tomcat9
INFO: Removing Component Uptime;11 from Server tomcat12
INFO: Removing Component Uptime;11 from Server tomcat14
INFO: Removing Component Uptime;11 from Server tomcat13
INFO: Removing Component Uptime;11 from Server tomcat10
INFO: Removing Component Uptime;11 from Server tomcat8
INFO: Removing Component Uptime;11 from Server tomcat7
INFO: Removing Component Uptime;11 from Server tomcat11
INFO: Removed file /tmp/tomcat9/uptime.war
INFO: Removed file /tmp/tomcat8/uptime.war
INFO: Removed file /tmp/tomcat11/uptime.war
INFO: Removed file /tmp/tomcat7/uptime.war
INFO: Removed file /tmp/tomcat11/uptime.war
INFO: Deploying Component Uptime;10 to Server tomcat14
INFO: Deploying Component Uptime;10 to Server tomcat13
INFO: Deploying Component Uptime;10 to Server tomcat11
INFO: Deploying Component Uptime;10 to Server tomcat7
INFO: Deploying Component Uptime;10 to Server tomcat12
INFO: Deploying Component Uptime;10 to Server tomcat9
INFO: Deploying Component Uptime;10 to Server tomcat8
INFO: Deploying Component Uptime;10 to Server tomcat10
```
