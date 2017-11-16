## Deployment failed to Uptime Dev at 11/15/2017 12:15
### Change Requests
```
INFO: Starting deployment #1436
INFO: Deploying Application "Uptime War for Tomcat;1" into Environment "Uptime Dev"
INFO: Deploying Component ansible_java_gantsign using Custom Action ansible_java_gantsign_action
uid=1008(omreleng) gid=0(root) groups=1008(omreleng)<br/>
Executing Ansible role 'gantsign.java' against server 'tc-dev.gotdns.com' ... <br/>
SSH Key is already configured<br/>
- downloading role 'java', owned by gantsign<br/>
- downloading role from https://github.com/gantsign/ansible-role-java/archive/4.4.0.tar.gz<br/>
- extracting gantsign.java to /etc/ansible/roles/gantsign.java<br/>
- gantsign.java (4.4.0) was installed successfully<br/>
- hosts: all<br/>  sudo: yes<br/>  gather_facts: false<br/>  <br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    ansible_sudo_pass: XXXXXXX<br/>    java_version: 8u144<br/>    java_install_dir: /opt/java<br/>    java_download_dir: {{<br/>    x_ansible_download_dir: |<br/>    default(ansible_env.HOME: +<br/>    '/.ansible/tmp/downloads'): }}<br/>    java_local_archive_dir: {{<br/>    playbook_dir: }}/files<br/>    java_use_local_archive: true<br/>    java_is_default_installation: true<br/>    java_fact_group_name: java<br/>    java_jdk_download_timeout_seconds: 600<br/>    java_mirror_base: http://download.oracle.com/otn-pub/java<br/>    java_jdk_redis_mirror: {{<br/>    java_mirror_base: }}/{{<br/>    java_otn_jdk_path: }}<br/>    java_jdk_download_id: 0<br/>    java_jce_download_timeout_seconds: 30<br/>    java_jce_redis_mirror: {{<br/>    java_mirror_base: }}/{{<br/>    java_otn_jce_path: }}<br/>   <br/>  pre_tasks:<br/>   <br/>  - name: Install python2 for Ansible<br/>    raw: bash -c "test -e /usr/bin/python || (apt -qqy update && apt install -qqy python-minimal)"<br/>    register: output<br/>    changed_when:<br/>    - output.stdout != ""<br/>    - output.stdout != "\r\n"<br/>  - name: Gathering Facts<br/>    setup:<br/>   <br/>  roles:<br/>     - { role: gantsign.java }<br/>
# tc-dev.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc-dev.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/31845.yml -i tc-dev.gotdns.com,<br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/31845.yml': line 11, column 29, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    java_download_dir: {{<br/>    x_ansible_download_dir: |<br/>                            ^ here<br/><br/>exception type: <class 'yaml.scanner.ScannerError'><br/>exception: while scanning for the next token<br/>found character that cannot start any token<br/>  in "<unicode string>", line 11, column 29<br/><br/>
INFO: Return code is 4
Exception at line 0: Custom Action ansible_java_gantsign_action for Component ansible_java_gantsign Failed: Return Code: 4<br/>
Stacktrace:<br/> server tomcat-dev<br/> dropzone 3<br/> deploy <br/> component ansible_java_gantsign<br/> application Uptime War for Tomcat;1<br/> avloop<br/> application Uptime War for Tomcat;1<br/> application Uptime War for Tomcat<br/> environment Uptime Dev<br/> global<br/>
INFO: Time taken 0.060000 seconds
```
