# Using LOBCDER with cadaver

For a quick access to lobcder we can also use cadaver. cadaver is a command-line WebDAV client for Unix. It supports file upload, download, on-screen display, namespace operations (move/copy), collection creation and deletion, and locking operations.

First of all, we need to install the cadaver package
<code>
$sudo apt-get install cadaver
</code>


Now we can log in with cadaver:
<code>
$cadaver https://lobcder.vph.cyfronet.pl/lobcder/dav
</code>


You will be asked for a username and a password. 


If you wish to log in to LOBCDER without typing your password or short token every time you can use the .netrc file. The .netrc file contains login and initialization information used by the auto-login process. It resides in the user's home directory.


To create it type: 
<code>
$echo "machine lobcder.vph.cyfronet.pl" >> $HOME/.netrc
$echo "login username" >> $HOME/.netrc
$echo "login password" >> $HOME/.netrc
</code>
