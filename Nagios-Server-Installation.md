Server Installation
https://assets.nagios.com/downloads/nagioscore/docs/Installing_Nagios_Core_From_Source.pdf#_ga=1.169767784.835604302.1461728067

===============================================================================================================
Installation Procedure for Nagios Remote Host Agent

i.Configure perl and other package and perl related module, We need this to support Perl script
 
yum install -y wget httpd php gcc glibc glibc-common gd gd-devel make net-snmp
yum install openssl-devel.x86_64 –y
yum install perl-Params-Validate.x86_64 –y
yum install perl-CPAN –y
 
install perl module
 
cpan Config::Tiny
cpan JSON
cpan Math::Calc::Units
cpan Nagios::Plugin
 
ii.Install the Nagios Plugins
 
Create a new nagios user account and give it a password
 
/usr/sbin/useradd nagios -p nagios 
 
mkdir ~/downloads
cd ~/downloads
SCP

cd nagios-plugins-2.0
 
Compile and install the plugins.
 
./configure --with-nagios-user=nagios --with-nagios-group=nagios --with-openssl=/usr/bin/openssl --enable-perl-modules
make
make install
 
The permissions on the plugin directory and the plugins will need to be fixed at this point, so run the following commands.
 
chown nagios.nagios /usr/local/nagios
chown -R nagios.nagios /usr/local/nagios/libexec
 
iii. Install xinetd
 
Fedora Core 6 doesn't ship with xinetd installed by default, so install it with the following command:
yum install xinetd
 
iv. Install the NRPE daemon
cd /root/download/nrpe-2.15
https://assets.nagios.com/downloads/nagioscore/docs/nrpe/NRPE.pdf
 
Compile the NRPE addon.
 
./configure
make all
 
Install the NRPE plugin (for testing), daemon, and sample daemon config file.
 
make install-plugin
make install-daemon
make install-daemon-config
 
Install the NRPE daemon as a service under xinetd.
 
make install-xinetd
Edit the /etc/xinetd.d/nrpe file and add the IP address of the monitoring server to the only_from directive.
 
only_from = 127.0.0.1 master.localdomain
 
Add the following entry for the NRPE daemon to the /etc/services file.
 
nrpe 5666/tcp # NRPE
 
 

 
Restart the xinetd service.
 
service xinetd restart
 
v.Edit the /usr/local/nagios/etc/nrpe.cfg and add below line in last
 
command[check_cassandra_mem]=/usr/bin/sudo /usr/local/nagios/libexec/cassandra.pl
command[check_cassandra_cluster]=/usr/bin/sudo /usr/local/nagios/libexec/check_cassandra_cluster.sh $ARG1$ -w 500 -c 200
 
==============================================================================================================
