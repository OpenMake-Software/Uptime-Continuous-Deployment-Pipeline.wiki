## Deployment failed to Uptime Integration at 10/31/2017 08:47
### Change Requests
```
INFO: Starting deployment #1155
INFO: Deploying Application "Uptime War for Tomcat" into Environment "Uptime Integration"
INFO: Starting Parallel Deployment of Component ansible_apache_jpnewman
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Using Credential for Server tomcat1
INFO: Using Credential for Server tomcat2
Executing Ansible role 'jpnewman.apache' against server 'tc2.gotdns.com' ... <br/>
Executing Ansible role 'jpnewman.apache' against server 'tc1.gotdns.com' ... <br/>
SSH Key is already configured<br/>
SSH Key is already configured<br/>
- downloading role 'apache', owned by jpnewman<br/>
- downloading role 'apache', owned by jpnewman<br/>
- downloading role from https://github.com/jpnewman/ansible-role-apache/archive/master.tar.gz<br/>
- downloading role from https://github.com/jpnewman/ansible-role-apache/archive/master.tar.gz<br/>
- extracting jpnewman.apache to /etc/ansible/roles/jpnewman.apache<br/>
- extracting jpnewman.apache to /etc/ansible/roles/jpnewman.apache<br/>
- jpnewman.apache (master) was installed successfully<br/>
 [WARNING]: - jpnewman.apache was NOT installed successfully: the specified<br/>role jpnewman.apache appears to already exist. Use --force to replace it.<br/>ERROR! - you can use --ignore-errors to skip failed roles and finish processing the list.<br/><br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_path: /etc/apache2<br/>    apache_default_vhost_file: 000-default.conf<br/>    apache_default_delete_vhost: true<br/>    apache_vhosts_file: gerrit.conf<br/>    ssl_cert_directory: /etc/pki/tls/certs<br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>    certificate_key_file: {{<br/>    ssl_cert_directory: }}/notsecure.key<br/>    apache_log_dir: /var/log/apache2<br/>    server_name: localhost<br/>   <br/>  roles:<br/>     - { role: jpnewman.apache }<br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_path: /etc/apache2<br/>    apache_default_vhost_file: 000-default.conf<br/>    apache_default_delete_vhost: true<br/>    apache_vhosts_file: gerrit.conf<br/>    ssl_cert_directory: /etc/pki/tls/certs<br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>    certificate_key_file: {{<br/>    ssl_cert_directory: }}/notsecure.key<br/>    apache_log_dir: /var/log/apache2<br/>    server_name: localhost<br/>   <br/>  roles:<br/>     - { role: jpnewman.apache }<br/>
# tc1.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc1.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc2.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc2.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/15899.yml -i tc1.gotdns.com,<br/>
ansible /tmp/15898.yml -i tc2.gotdns.com,<br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/15898.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/15899.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
INFO: Return code is 4
INFO: Return code is 4
Exception at line 0: Custom Action ansible_apache_jpnewman_action for Component ansible_apache_jpnewman Failed: Return Code: 4<br/>
Stacktrace:<br/>    server tomcat2<br/>    dropzone 21<br/>    deploy <br/>    component ansible_apache_jpnewman<br/>    application Uptime War for Tomcat;1<br/>    avloop<br/>    application Uptime War for Tomcat<br/>    environment Uptime Integration<br/>    global<br/>
INFO: Time taken 0.210000 seconds
```
