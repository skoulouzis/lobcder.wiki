# GridFTP
Pull the docker image: 

`sudo docker pull alogo53/gridftp`

Start it:

`sudo docker run -t -i alogo53/gridftp /bin/bash`

restart the server:

`/etc/init.d/globus-gridftp-server restart`

Copy the user certificates to the host machine:

`sudo docker ps`

`sudo docker cp fe379af583ef:/root/.globus $HOME`

change owner:

`sudo chown -R $USER $HOME/.globus`

Initialize the proxy certificate with GRID pass phrase 'pass':

`grid-proxy-init -debug`

Test it:

`globus-url-copy -v file:/etc/group gsiftp://172.17.0.2/tmp/group`
