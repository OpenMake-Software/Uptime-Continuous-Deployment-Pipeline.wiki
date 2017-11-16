## Deployment failed to Uptime Dev at 11/15/2017 12:02
### Change Requests
```
INFO: Starting deployment #1434
INFO: Deploying Application "Uptime War for Tomcat;1" into Environment "Uptime Dev"
INFO: Deploying Component ansible_oracle_java_hansnans using Custom Action ansible_oracle_java_hansnans_action
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
Executing Ansible role 'hansnans.oracle-java' against server 'tc-dev.gotdns.com' ... <br/>
SSH Key is already configured<br/>
- downloading role 'oracle-java', owned by hansnans<br/>
- downloading role from https://github.com/hansnans/ansible-role-oracle-java/archive/master.tar.gz<br/>
- extracting hansnans.oracle-java to /etc/ansible/roles/hansnans.oracle-java<br/>
- hansnans.oracle-java (master) was installed successfully<br/>
- hosts: all<br/>  gather_facts: false<br/>  <br/>  vars:<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: hansnans.oracle-java }<br/>
# tc-dev.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc-dev.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/29394.yml -i tc-dev.gotdns.com,<br/>
<br/>PLAY [all] *********************************************************************<br/>
<br/>TASK [Install python2 for Ansible] *********************************************<br/>
changed: [tc-dev.gotdns.com]<br/>
<br/>TASK [Gathering Facts] *********************************************************<br/>
fatal: [tc-dev.gotdns.com]: FAILED! => {"changed": false, "failed": true, "module_stderr": "Shared connection to tc-dev.gotdns.com closed.\r\n", "module_stdout": "Please login as the user \"ec2-user\" rather than the user \"root\".\r\n\r\n", "msg": "MODULE FAILURE", "rc": 0}<br/>
 to retry, use: --limit @/tmp/29394.retry<br/><br/>PLAY RECAP *********************************************************************<br/>tc-dev.gotdns.com          : ok=1    changed=1    unreachable=0    failed=1   <br/><br/>
 [WARNING]: sftp transfer mechanism failed on [tc-dev.gotdns.com]. Use<br/>ANSIBLE_DEBUG=1 to see detailed information<br/> [WARNING]: scp transfer mechanism failed on [tc-dev.gotdns.com]. Use<br/>ANSIBLE_DEBUG=1 to see detailed information<br/><br/>
INFO: Return code is 2
Exception at line 0: Custom Action ansible_oracle_java_hansnans_action for Component ansible_oracle_java_hansnans Failed: Return Code: 2<br/>
Stacktrace:<br/> server tomcat-dev<br/> dropzone 7<br/> deploy <br/> component ansible_oracle_java_hansnans<br/> application Uptime War for Tomcat;1<br/> avloop<br/> application Uptime War for Tomcat;1<br/> application Uptime War for Tomcat<br/> environment Uptime Dev<br/> global<br/>
INFO: Time taken 0.080000 seconds
```
