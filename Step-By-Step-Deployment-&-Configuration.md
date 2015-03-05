This deployment and configuration is done on an Ubuntu 14.04 machine. 
# Prerequisites

To install Oracle Java type: 

`$ sudo add-apt-repository ppa:webupd8team/java`   
`$ sudo apt-get update`   
`$ sudo apt-get install oracle-java7-installer`

LOBCDER depends on MySQL to hold its logical file system. We also need git and maven to checkout and build the code:  

 `$sudo apt-get -q -y --force-yes  install mysql-server mysql-client maven2 git`

Download & extract Apache Tomcat (Use Tomcat 6): 

`$wget http://apache.mirror.triple-it.nl/tomcat/tomcat-6/v6.0.43/bin/apache-tomcat-6.0.43.tar.gz`   
`$tar -xavf apache-tomcat-6.0.43.tar.gz`  

Set the Java environment variables in Tomcat. in the the bin directory with Create a file named `setenv.sh` in apache-tomcat-6.0.43/bin and set its contents:
 
`JAVA_HOME=/usr/lib/jvm/java-7-oracle/`   
`JRE_HOME=/usr/lib/jvm/java-7-oracle/`

Download the deployment script: 

`$wget https://raw.githubusercontent.com/skoulouzis/lobcder/dev/lobcder-master/scripts/deployMaster.sh`  


Create a file named `storageFile` (the name is not important) to contain the URL's and credentials of your storage backends. Assuming we can use two storage backends, an sftp and a webdav, the file will look like this: 

`sftp://user1@hostname1/home/user user password`  
`webdavssl://user2@hostname2/some/path user2 password`

# Deployment 
Now we can run the build and deployment script:

`./deployMaster.sh -n lobcderDB -p lobcderDBPassword -u root -a mysqlRootPassword -f storageFile -l lobcderAdmin -s lobcderAdmin -c ./apache-tomcat-6.0.43`

The arguments for the script are:  
-n Database name. This will hold the logical file system  
-p Database password for the lobcder service user. This is the user that will make the queries for file names, storage backend passwords, replication, etc.  
-u mysql username. The root DB name  
-a mysql password. The root password  
-l lobcder admin username  
-s lobcder admin password 
-f Storage site description file. Format: . Available implementations: sftp://host:PORT/, swift(ssl)://host:PORT/, webdav(ssl)://host:PORT/, file://host:PORT/  
-c Path where tomcat is. The equivelat of $CATALINA_HOME   

After some time and a lot of messages and if everything went OK you will see this message: 

`If everything went OK look at ./apache-tomcat-6.0.43/webapps/lobcder/WEB-INF/classes/lobcder.properties`
 

# Configuration

Although in theory LOBCDER is ready you have to check the lobcder.properties file to tune LOBCDER. Edit the `./apache-tomcat-7.0.59/webapps/lobcder/WEB-INF/classes/lobcder.properties` to set the properties you want: 

### `replication.policy`
Sets the replication policy:

* `replication.policy=nl.uva.cs.lobcder.replication.policy.FullRedundancyReplicationPolicy` : Copies all files to all available storage backends 

* `replication.policy=nl.uva.cs.lobcder.replication.policy.FirstSiteReplicationPolicy`: Copies all files to the first storage backend added (for this example that would be sftp://user1@hostname1/home/user user password)

* `replication.policy=nl.uva.cs.lobcder.replication.policy.FastestSiteReplicationPolicy`: Copies all files to the fastest storage backend. This is a weighted random selection where the fastest site is more likely to be selected

* `replication.policy=nl.uva.cs.lobcder.replication.policy.RandomReplicationPolicy` : Copies all files to a random storage backend

### `replication.number.of.sites`
Set the number of sites to replicate files to. This property only affects  replication policy `FastestSiteReplicationPolicy` & `RandomReplicationPolicy`

### `redirect.get`
Specifies if LOBCDER will redirect GET requests. This only works with LOBCDER workers so you need to set it to false: `redirect.get=false`

### `backend.working.folder.name`
It is the base directory to save files on the storage backends. If the base directory is set to:  `LOBCDER-REPLICA` and the folder doesn't exist on the backend, it will be cerated. So for example in `sftp://user1@hostname1/home/user` all files will be saved in `/home/user/LOBCDER-REPLICA` 

### `do.request.loging`
Enable/disable logging requests into the database.

### `sweepers.interval`
The interval for the replication and delete sweepers to run in mills 

### `metadata.repository.use`
Whether or not to use a metadata repository. This property is specific the to the metadata repository and should set to false: `metadata repository=false`

### `do.prediction`
This is about experimental features and should be set to false: `do.prediction=false`

### `sdn.controller.use`
This is about experimental features and should be set to false: `sdn.controller.use=false`

### tokens.deletesweep.count
Not in use. 

### mi.cert.pub.der 
The file of the public key used to validate tickets. If you don't want users with VPH-Share accounts to be able to use LOBCDER replace this with `mi.cert.pub.der=NON`

###  mi.cert.alg
The algorithm used for validate tickets can be DAS or RSA


After you set the properties start tomcat: 

`./apache-tomcat-6.0.43/bin/startup.sh`

You should have a WebDAV server at `http://localhost:8080/lobcder/dav`

 
