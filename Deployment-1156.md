## Deployment failed to Uptime Testing at 10/31/2017 08:47
### Change Requests
```
INFO: Starting deployment #1156
INFO: Deploying Application "Uptime War for Tomcat" into Environment "Uptime Testing"
INFO: Starting Parallel Deployment of Component ansible_apache_jpnewman
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Using Credential for Server tomcat6
INFO: Using Credential for Server tomcat5
INFO: Using Credential for Server tomcat4
INFO: Using Credential for Server tomcat3
Executing Ansible role 'jpnewman.apache' against server 'tc4.gotdns.com' ... <br/>
Executing Ansible role 'jpnewman.apache' against server 'tc3.gotdns.com' ... <br/>
Executing Ansible role 'jpnewman.apache' against server 'tc5.gotdns.com' ... <br/>
SSH Key is already configured<br/>
Executing Ansible role 'jpnewman.apache' against server 'tc6.gotdns.com' ... <br/>
SSH Key is already configured<br/>
SSH Key is already configured<br/>
SSH Key is already configured<br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_path: /etc/apache2<br/>    apache_default_vhost_file: 000-default.conf<br/>    apache_default_delete_vhost: true<br/>    apache_vhosts_file: gerrit.conf<br/>    ssl_cert_directory: /etc/pki/tls/certs<br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>    certificate_key_file: {{<br/>    ssl_cert_directory: }}/notsecure.key<br/>    apache_log_dir: /var/log/apache2<br/>    server_name: localhost<br/>   <br/>  roles:<br/>     - { role: jpnewman.apache }<br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_path: /etc/apache2<br/>    apache_default_vhost_file: 000-default.conf<br/>    apache_default_delete_vhost: true<br/>    apache_vhosts_file: gerrit.conf<br/>    ssl_cert_directory: /etc/pki/tls/certs<br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>    certificate_key_file: {{<br/>    ssl_cert_directory: }}/notsecure.key<br/>    apache_log_dir: /var/log/apache2<br/>    server_name: localhost<br/>   <br/>  roles:<br/>     - { role: jpnewman.apache }<br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_path: /etc/apache2<br/>    apache_default_vhost_file: 000-default.conf<br/>    apache_default_delete_vhost: true<br/>    apache_vhosts_file: gerrit.conf<br/>    ssl_cert_directory: /etc/pki/tls/certs<br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>    certificate_key_file: {{<br/>    ssl_cert_directory: }}/notsecure.key<br/>    apache_log_dir: /var/log/apache2<br/>    server_name: localhost<br/>   <br/>  roles:<br/>     - { role: jpnewman.apache }<br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_path: /etc/apache2<br/>    apache_default_vhost_file: 000-default.conf<br/>    apache_default_delete_vhost: true<br/>    apache_vhosts_file: gerrit.conf<br/>    ssl_cert_directory: /etc/pki/tls/certs<br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>    certificate_key_file: {{<br/>    ssl_cert_directory: }}/notsecure.key<br/>    apache_log_dir: /var/log/apache2<br/>    server_name: localhost<br/>   <br/>  roles:<br/>     - { role: jpnewman.apache }<br/>
# tc5.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc5.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc3.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc3.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc6.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc6.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ansible /tmp/16341.yml -i tc5.gotdns.com,<br/>
# tc4.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no ho
ansible /tmp/16340.yml -i tc6.gotdns.com,<br/>
ansible /tmp/16358.yml -i tc3.gotdns.com,<br/>
ansible /tmp/16342.yml -i tc4.gotdns.com,<br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16341.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16342.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16358.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16340.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
INFO: Return code is 4
INFO: Return code is 4
INFO: Return code is 4
INFO: Return code is 4
Exception at line 0: Custom Action ansible_apache_jpnewman_action for Component ansible_apache_jpnewman Failed: Return Code: 4<br/>
Stacktrace:<br/>    server tomcat3<br/>    dropzone 21<br/>    deploy <br/>    component ansible_apache_jpnewman<br/>    application Uptime War for Tomcat;1<br/>    avloop<br/>    application Uptime War for Tomcat<br/>    environment Uptime Testing<br/>    global<br/>
INFO: Time taken 0.170000 seconds
```
