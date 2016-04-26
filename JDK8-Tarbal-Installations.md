# JDK8 Tarbal Installations

 1. Download JDK8 latest version(i.e. jdk_version.tar.gz) from Oracle.com
 2. tar -xvf /apps/jdk-8u45-linux-x64.tar.gz -C /apps
 3. mv  /apps/jdk1.8.0_45 /apps/jdk8
 4. chown -R ccrccloudop:cisco /apps/jdk8
 5. cd /apps/jdk8/
     update-alternatives --install /usr/bin/java java /apps/jdk8/bin/java 100  
     update-alternatives --config java

     update-alternatives --install /usr/bin/javac javac /apps/jdk8/bin/javac 100
     update-alternatives --config javac
 6. Configure environment properties in vi ~/.bash_profile
     #SET JAVA_HOME in ~/.bash_profile  (under ccrccloudop)
     JAVA_HOME="/apps/jdk8" 
     export JAVA_HOME
