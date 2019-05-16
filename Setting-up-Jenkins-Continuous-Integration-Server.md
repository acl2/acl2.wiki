# Setup the firewall (for Ubuntu)

`sudo ufw allow 22;`  
`sudo ufw enable;`  
`sudo ufw allow 8080/tcp;`  



There are no ufw commands for setting up the port forwards, so it must be done via configuraton files. Add the lines below to /etc/ufw/before.rules, before the filter section, right at the top of the file:

`*nat`  
`:PREROUTING ACCEPT [0:0]`  
`-A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080`  
`COMMIT`  

Then restart and enable ufw to start on boot:
sudo ufw enable

sudo ufw status

from https://serverfault.com/questions/238563/can-i-use-ufw-to-setup-a-port-forward

# Install Java 8

sudo apt install openjdk-8-jre


# Install jenkins

Follow the Linux, Debian/Ubuntu instructions at https://jenkins.io/doc/book/installing/

I'm trying out updating Jenkins using apt instead of manually downloading the war image.  I think it'll work, because the instructions directly add and use the jenkins apt repository.


# Jenkins plugins

First time around, I installed a bunch of plugins.  I was still learning.  Unfortunately, lots of plugins also meant lots of security vulnerabilities, and lots of manual updating of our Jenkins installation.  This time around, I'm trying to install as few plugins as possible.  Here's what I've installed.  The versions are only included as a way to help determine which plugin I mean, since the plugin namespace is a mess.

"GitHub" v1.29.4


# Account Info

Jenkins used to use acl2jenkins@gmail.com and github's acl2jenkins account to push changes.  In 2019, I changed it such that it uses acl2buildserver@gmail.com and github's acl2buildserver account to push changes.  It seemed better to generalize the name.

# /var/lib/jenkins/env.sh 

It contained the following, but I suspect it needs to be changed to reference the acl2 build server instead

`#!/bin/bash`

`alias startjob='bash'`  
`git config --global user.email "ragerdl@gmail.com"`  
`git config --global user.name "David L. Rager"`  

# Installing CCL

It's debatable where CCL should be installed.  Since CCL doesn't have a `make install` command, it's really up to us where to put it.  I put it in `/opt/src/ccl`, make it only writable by the `ragerdl` user, make it readable and Xecutable by all, and make a symlink to it from `/usr/local/bin`.  It might be better to put the source code in `/usr/local/src/ccl`, but that would resemble following some sort of Linux standard that uses `make install`, which we're not.  So, I pick another random place (`/opt/src/`) kind of known for containing source code.

`sudo mkdir /opt/src`  
`sudo chown ragerdl /opt/src`  
`sudo chgrp ragerdl /opt/src`
`cd /opt/src`  
`git clone https://github.com/Clozure/ccl.git ccl`  
`curl -L -O https://github.com/Clozure/ccl/releases/download/v1.12-dev.5/linuxx86.tar.gz`  
`cd ccl`  
`tar xf ../linuxx86.tar.gz`  