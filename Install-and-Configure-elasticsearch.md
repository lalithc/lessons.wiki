1. Prepare VM configurations in all the hosts. 
  a. Add entries in /etc/hosts
     eg. 192.168.224.132 master master.localdomain
         192.168.224.133 puppet puppet.localdomain
         192.168.224.131 puppet01 puppet01.localdomain
  
  b. Update the host configuration in all the hosts: /etc/sysconfig/network
      NETWORKING=yes
      HOSTNAME=<currenthostname>    # master.localdomain
 
  c. Check ping between servers
     ping master
     ping puppet
     facter ipaddress # to know current host id
     factor fqdn  # to know fully qualifies domain name 'master.localdomain'

2. Configure master node. 
  a. Download and extract the elasticsearch tarbal version.

    i. mkdir -p /apps

    ii. wget --output-document=/apps/elasticsearch-2.3.2.tar.gz https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/ 
tar/elasticsearch/2.3.2/elasticsearch-2.3.2.tar.gz -

   iii. tar -xvf elasticsearch-2.3.2.tar.gz -C /apps

   iv. mv elasticsearch-2.3.2 elasticsearch

    v. set JAVA_HOME environment variable.

   vi. change the following elasticsearch configurations: /apps/elasticsearch/

        cluster.name: fastit_cluster  # use any name but it shud be same for all nodes.

        node.name: node-1   # use any name

        network.host: <current ipaddress>

        discovery.zen.ping.unicast.hosts: ["master.localdomain:9300", "puppet.localdomain:9300"]

    v. start elasticsearch node in deamon mode.

       cd /apps/elasticsearch

       bin/elasticsearch -d

    vi. Install plugins 

       cd /apps/elasticsearch

       bin/plugin install lmenezes/elasticsearch-kopf

       bin/plugin install mobz/elasticsearch-head

 Test the environemnt 


<<ipaddress>>:9200/

<<ipaddress>>:9200/_plugin/kopf

<<ipaddress>>:9200/_plugin/head

explore cat API

1.<<ipaddress>>:9200/_cat
 will give list of API's.               
  


   