This deployment and configuration is done on an Ubuntu 14.04 machine. 
# Prerequisites

The code is tested on Oracle JAVA 7 but should work on OpenJDK. To install it run:

`$sudo apt-get install openjdk-7-jdk`

LOBCDER depends on MySQL to hold its logical file system. We also need git and maven to checkout and build the code:  

 `$sudo apt-get -q -y --force-yes  install mysql-server mysql-client maven2 git`

Download the deployment script: 

`$wget https://github.com/skoulouzis/lobcder/blob/dev/lobcder-master/scripts/deployMaster.sh`

Create a file to contain the URL's and credentials of your storage backends. Assuming we can use two storage backends, an sftp and a webdav, the file will look like this: 

`sftp://user1@hostname1 user password`  
`webdavssl://user2@hostname2 user2 password`

