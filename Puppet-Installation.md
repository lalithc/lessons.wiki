### On the Master
1. change hostname by changing the following configuration:

 a. vi /etc/sysconfig/network
  NETWORKING=yes
  HOSTNAME=<hostname>.localdomain

 b. run the following command.
    hostname <hostname>.localdomain

 c. add server entries in /etc/hosts to identify other servers
    192.168.224.131 master master.localdomain
    192.168.224.129 puppet puppet.localdomain
    192.168.224.132 puppet01 puppet01.localdomain

 d. restart network service using the following command:
    service network restart

2. Install puppet master using the following steps:

  a. rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm
     the above command will install required repositories to install puppet packages

  b. yum install puppet-server -y
     this command will install all the required puppet packages including hiera tools.

  c. Test the version: puppet --version , ruby --version, hiera --version

### On the Agent

1.change hostname by changing the following configuration. [REPEAT the above STEPS] 

2. Install puppet agent using the following steps:

  a. rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm
     the above command will install required repositories to install puppet packages

  b. yum install puppet -y
     this command will install all the required puppet packages including hiera tools.

  c. Test the version: puppet --version , ruby --version, hiera --version 
  
### Configure SSL settings between Puppet master and agent servers:

 a. On the Agent: 

     puppet agent -t --server=master.localdomain --environment=dev

     The above command output should be like the bellow:


Info: Creating a new SSL key for puppet.localdomain
Info: Caching certificate for ca
Info: csr_attributes file loading from /etc/puppet/csr_attributes.yaml
Info: Creating a new SSL certificate request for puppet.localdomain
Info: Certificate Request fingerprint (SHA256): 22:17:B0:A0:A7:07:45:AC:3C:C9:2A:D2:CA:61:6A:A6:F5:EA:18:B8:40:FE:E5:7F:3F:8F:52:57:1E:F3:ED:F9
Info: Caching certificate for ca
Exiting; no certificate found and waitforcert is disabled
  

    b. On the Master:  

Run the following command to sign the request

         puppet cert --sign puppet.localdomain
         
   the above command will generate the following output.

Notice: Signed certificate request for puppet.localdomain
Notice: Removing file Puppet::SSL::CertificateRequest puppet.localdomain at '/var/lib/puppet/ssl/ca/requests/puppet.localdomain.pem'

 c. Configure modules for each puppet agent and try the sample modules.
  

