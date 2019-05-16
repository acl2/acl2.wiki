Setup the firewall (for Ubuntu)

sudo ufw allow 22
sudo ufw enable
sudo ufw allow 8080/tcp



There are no ufw commands for setting up the port forwards, so it must be done via configuraton files. Add the lines below to /etc/ufw/before.rules, before the filter section, right at the top of the file:

`*nat`
`:PREROUTING ACCEPT [0:0]`
`-A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080`
`COMMIT`

Then restart and enable ufw to start on boot:
sudo ufw enable

sudo ufw status

from https://serverfault.com/questions/238563/can-i-use-ufw-to-setup-a-port-forward

Install Java 8

sudo apt install openjdk-8-jre


To install jenkins, follow the Linux, Debian/Ubuntu instructions here:

https://jenkins.io/doc/book/installing/

I'm trying out updating it using apt instead of manually downloading the war image.  I think it'll work, because 