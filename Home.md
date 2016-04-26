# Welcome to the lessons wiki!
## Lesson I: Local Environment Setup
1. Configure VM
  a. Download VM from http://snap.stanford.edu/class/cs246-data/vm/
  b. Download and install Oracle VirtualBox from https://www.virtualbox.org/wiki/Downloads
  c. Configure VM: File -> New -> Select cs246.vdi.
  d. Change settings -> Network -> Bridged Adapter
2. Install JDK8
  a. Download jdk latest version
  b. cp <jdk-xx-.gz> ~/
  c. tar -xvf jdk-xx-tar.gz
  d. mv jdk-1.8_xx jdk8
  e. cd /apps/jdk8/
  f. Update alternatives using the following commands:
update-alternatives --install /usr/bin/java java /apps/jdk8/bin/java 100  
update-alternatives --config java


update-alternatives --install /usr/bin/javac javac /apps/jdk8/bin/javac 100
update-alternatives --config javac


--  SET JAVA_HOME in ~/.bash_profile  (under ccrccloudop)
JAVA_HOME="/apps/jdk8"
export JAVA_HOME



   