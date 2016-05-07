1. Download tomcat tar.gz version : wget --output-document=/apps/apache-tomcat-7.0.69.tar.gz http://www-us.apache.org/dist/tomcat/tomcat-7/v7.0.69/bin/apache-tomcat-7.0.69.tar.gz

2. tar -xvf apache-tomcat-7.0.69.tar.gz 
3. mv /apps/apache-tomcat-7.0.69 /apps/apache-tomcat

4. setting environment variables:

   CATALINA_HOME = "/apps/apache-tomcat"
   
   JAVA_HOME="/apps/jdk8"
   PATH=$PATH:$JAVA_HOME/bin
   export 

   