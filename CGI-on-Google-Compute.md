# Install Rebol2/3/ren-c as CGI on Apache2 on Google Compute

This document explains briefly how to install rebol variants as CGI on a Google Compute Instance (Ubuntu 14.04)

## Create your keys

Before you do anything else, create your secret and public keys.  Follow these [instructions](https://cloud.google.com/compute/docs/instances/adding-removing-ssh-keys#createsshkeys) to create your keys.

In linux the keys are found at `~/.ssh` and are `my-ssh-key` (private)  `my-ssh-key.pub` (public)

## Setup the VM

- Follow the instructions [here](https://cloud.google.com/compute/docs/quickstart-linux) on how to setup a linux VM. You can choose Ubuntu 14.04 or whatever.  On the right hand pane you'll see the estimated charges.  A microserver will cost about USD4.50 a month. 
A small g1-small (1 vCPU, 1.7 GB memory) server about USD14/month with a 10Gb SSD. Also the location affects the charges.  Choose a USA location.

- Use the public key above as your SSH key which is attached to this VM.  Without a key, you won't be able to access the VM.

- Ask for a static IP which you'll need for CGI.

## Connect to VM

I used the BitVise SSH Client to access my instance. My user name is Graham as in the public key created above, and I imported the private key using the BitVise client key manager.  For authentication I used the public key method.

## Setup Apache

- https://cloud.google.com/compute/docs/tutorials/basic-webserver-apache

## Where things are

- Apache is at `/etc/apache2`

- Apache config files are at `/etc/apache2`

- Web pages are at `/var/www/html/`

- We want CGI at `/var/www/cgi-bin/`

## Configure CGI

At the end of the file `/etc/apache2/apache2.conf` add this line 

    AddHandler cgi-script .reb .r

so that all files ending in `.reb` and `.r` are treated as CGI.

Now as default, cgi-bin is placed at `/user/lib/cgi-bin`.  We want to move that to `/var/www/cgi-bin`

See https://askubuntu.com/questions/797226/how-to-configure-cgi-in-ubuntu

    sudo mkdir -p /var/www/cgi-bin/
    sudo chown $USER:www-data /var/www/cgi-bin/

And in `/etc/apache2/conf-available/serve-cgi-bin.conf`

change the cgi-bin path to look like this:

	<IfModule mod_alias.c>
	        <IfModule mod_cgi.c>
	                Define ENABLE_USR_LIB_CGI_BIN
	        </IfModule>

	        <IfModule mod_cgid.c>
	                Define ENABLE_USR_LIB_CGI_BIN
	        </IfModule>

	        <IfDefine ENABLE_USR_LIB_CGI_BIN>
	                ScriptAlias /cgi-bin/ /var/www/cgi-bin/
	                <Directory "/var/www/cgi-bin">
	                        AllowOverride None
	                        Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
	                        Require all granted
	                </Directory>
	        </IfDefine>
	</IfModule>

Now enable CGI and restart the service

    sudo a2enmod cgid
    sudo service apache2 stop
    sudo service apache2 start

## Add renc and rebol2 as CGI

We are going to install the binaries in /sbin/

	# ren-c - get the latest binary from http://metaeducation.s3.amazonaws.com/index.html
	cd /sbin
	sudo wget http://metaeducation.s3.amazonaws.com/travis-builds/0.4.40/r3-41a1a83
	sudo mv r3-41a1a83 r3
	sudo chmod +x ./r3

	# Rebol2
	sudo wget http://www.rebol.com/downloads/v278/rebol-core-278-4-10.tar.gz
	sudo tar -zxvf rebol-core-278-4-10.tar.gz
	sudo cp rebol-core/rebol ./rebol
	sudo rm rebol-core/rebol
	sudo rmdir rebol-core
	sudo rm rebol-core-278-4-10.tar.gz

You can now check to see if these are working with

    # ren-c
    /sbin/r3
    # rebol2
    /sbin/rebol

## CGI scripts 

Place your CGI scripts at /var/www/cgi-bin and make sure that they are owned by yourself and not root

	sudo chown $USER:www-data /var/www/cgi-bin/*

The header for the Ren-c scripts is

    #!/sbin/r3 -s

and for Rebol2

    #!/sbin/rebol -cs

## Examples

See [stackoverflow](http://stackoverflow.com/questions/14123618/how-to-write-a-hello-world-cgi-with-rebol-3) and the rebol.org libraries for rebol2 examples

## Logs

If things go wrong, check the Apache2 logs

    cat /var/log/apache2/error.log
