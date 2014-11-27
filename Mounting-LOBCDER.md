# Mounting LOBCDER manually on Linux

First of all, we need to install the davfs2 package. davfs2 provides the ability to access WebDAV resources like a typical filesystem, allowing for use by standard applications with no built-in support for WebDAV. 



<code>
 $sudo apt-get install davfs2
</code>


Next create, create the mount directory:

<code>
$sudo mkdir /media/$USER/lobcder
</code>
 
  * Now we are ready to mount lobcder. 

<code>
$sudo mount -t davfs https://lobcder.vph.cyfronet.pl/lobcder/dav \
/media/$USER/lobcder -o rw,uid=$USER
</code>

  * You will be asked for a username and a password.  
  * Next we press 'y' to accept lobcder's certificate and lobcder is mounted on our machine. 

