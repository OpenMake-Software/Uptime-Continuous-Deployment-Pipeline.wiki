## Deployment failed to Uptime Production at 10/31/2017 08:48
### Change Requests
```
INFO: Starting deployment #1157
INFO: Deploying Application "Uptime War for Tomcat" into Environment "Uptime Production"
INFO: Starting Parallel Deployment of Component ansible_apache_jpnewman
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Deploying Component ansible_apache_jpnewman using Custom Action ansible_apache_jpnewman_action
INFO: Using Credential for Server tomcat10
INFO: Using Credential for Server tomcat13
INFO: Using Credential for Server tomcat11
INFO: Using Credential for Server tomcat7
INFO: Using Credential for Server tomcat9
INFO: Using Credential for Server tomcat12
INFO: Using Credential for Server tomcat14
INFO: Using Credential for Server tomcat8
Executing Ansible role 'jpnewman.apache' against server 'tc12.gotdns.com' ... <br/>
SSH Key is already configured<br/>
Executing Ansible role 'jpnewman.apache' against server 'tc13.gotdns.com' ... <br/>
Executing Ansible role 'jpnewman.apache' against server 'tc10.gotdns.com' ... <br/>
SSH Key is already configured<br/>
Executing Ansible role 'jpnewman.apache' against server 'tc14.gotdns.com' ... 
Executing Ansible role 'jpnewman.apache' against server 'tc9.gotdns.com' ... <br/>
Executing Ansible role 'jpnewman.apache' against server 'tc7.gotdns.com' ... <br/>
Executing Ansible role 'jpnewman.apache' against server 'tc11.gotdns.com' ... <br/>
Executing Ansible role 'jpnewman.apache' against server 'tc8.gotdns.com' ... <br/>
SSH Key is already configured<br/>
SSH Key is already configured<br/>
SSH Key is already configured<br/>
SSH Key is already configured<br/>
SSH Key is already configured<br/>
SSH Key is already configured<br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_path: /etc/apac
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_path: /etc/apache2<br/>    apache_default_vhost_file: 000-default.conf<br/>    apache_default_delete_vhost: true<br/>    apache_vhosts_file: gerrit.conf<br/>    ssl_cert_directory: /etc/pki/tls/certs<br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>    certificate_key_file: {{<br/>    ssl_cert_directory: }}/notsecure.key<br/>    apache_log_dir: /var/log/apache2<br/>    server_name: localhost<br/>   <br/>  roles:<br/>     - { role: jpnewman.apache }<br/>
 [WARNING]: - jpnewman.apache (master) is already installed - use --force to<br/>change version to unspecified<br/><br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_
ansible /tmp/16969.yml -i tc7.gotdns.com,<br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user:
# tc14.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc14.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_path: /etc/apache2<br/>    apache_default_vhost_file: 000-default.conf<br/>    apache_default_delete_vhost: true<br/>    apache_vhosts_file: gerrit.conf<br/>    ssl_cert_directory: /etc/pki/tls/certs<br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>    certificate_key_file: {{<br/>    ssl_cert_directory: }}/notsecure.key<br/>    apache_log_dir: /var/log/apache2<br/>    server_name: localhost<br/>   <br/>  roles:<br/>     - { role: jpnewman.apache }<br/>ansible /tmp/16962.yml -i tc13.gotdns.com,<br/>
ansible /tmp/16964.yml -i tc10.gotdns.com,<br/>ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_
# tc7.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc7.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc12.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc12.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc13.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc13.gotdns.com SSH-2.0-OpenSSH_7.4
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_
# tc10.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc10.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_path: /etc/apache2<br/>    apache_default_vhost_file: 000-default.conf<br/>    apache_default_delete_vhost: true<br/>    apache_vhosts_file: gerrit.conf<br/>    ssl_cert_directory: /etc/pki/tls/certs<br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>    certificate_key_file: {{<br/>    ssl_cert_directory: }}/notsecure.key<br/>    apache_log_dir: /var/log/apache2<br/>    server_name: localhost<br/>   <br/>  roles:<br/>     - { role: jpnewman.apache }<br/>ansible /tmp/16963.yml -i tc9.gotdns.com,<br/>
# tc11.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc11.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
# tc9.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc9.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
- hosts: all<br/>  vars:<br/>    ansible_ssh_user: ec2-user<br/>    apt_cache_valid_time: 600<br/>    apache_path: /etc/apache2<br/>    apache_default_vhost_file: 000-default.conf<br/>    apache_default_delete_vhost: true<br/>    apache_vhosts_file: gerrit.conf<br/>    ssl_cert_directory: /etc/pki/tls/certs<br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>    certificate_key_file: {{<br/>    ssl_cert_directory: }}/notsecure.key<br/>    apache_log_dir: /var/log/apache2<br/>    server_name: localhost<br/>   <br/>  roles:<br/>     - { role: jpnewman.apache }<br/>ansible /tmp/16965.yml -i tc8.gotdns.com,<br/>
# tc8.gotdns.com SSH-2.0-OpenSSH_7.4<br/>no hostkey alg<br/># tc8.gotdns.com SSH-2.0-OpenSSH_7.4<br/><br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16962.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16966.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16965.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
INFO: Return code is 4
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16969.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16961.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16964.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16967.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
ERROR! Syntax Error while loading YAML.<br/><br/><br/>The error appears to have been in '/tmp/16963.yml': line 11, column 27, but may<br/>be elsewhere in the file depending on the exact syntax problem.<br/><br/>The offending line appears to be:<br/><br/>    certificate_file: {{<br/>    ssl_cert_directory: }}/notsecure.crt<br/>                          ^ here<br/><br/>exception type: <class 'yaml.parser.ParserError'><br/>exception: while parsing a block mapping<br/>  in "<unicode string>", line 3, column 5<br/>did not find expected key<br/>  in "<unicode string>", line 11, column 27<br/><br/>
INFO: Return code is 4
INFO: Return code is 4
INFO: Return code is 4
INFO: Return code is 4
INFO: Return code is 4
INFO: Return code is 4
INFO: Return code is 4
Exception at line 0: Custom Action ansible_apache_jpnewman_action for Component ansible_apache_jpnewman Failed: Return Code: 4<br/>
Stacktrace:<br/>    server tomcat7<br/>    dropzone 21<br/>    deploy <br/>    component ansible_apache_jpnewman<br/>    application Uptime War for Tomcat;1<br/>    avloop<br/>    application Uptime War for Tomcat<br/>    environment Uptime Production<br/>    global<br/>
INFO: Time taken 0.270000 seconds
```
