
## Prerequisites

- Vagrant
- VM provider - tested on VirtualBox
- for Windows msysgit or another way to provide a bash shell and the ssh executable

## Get the project 

$ git clone git@github.com:cfalguiere/BrickInventory.git
$ cd BrickInventory/

Set up the Ubuntu box

$ vagrant up 

Wait until everything is downloaded

If Vagrant compains about port 8000 being alread in use, change the port 8000 forwarding in Vagrantfile 

For instance   
```bash
config.vm.network "forwarded_port", guest: 8000, host: *18000*
```
Do not change the guest port

## Run the tests

$ vagrant ssh

You're into the VM. 
All files lying in the directory where you ran vagrant up are available at /vagrant.

$ cd /vagrant/brickInventory 
$ npm test

Wait until everything is downloaded. 
I could not get rid of this request. Reply whatever is your choice.
[?] May bower anonymously report usage statistics to improve the tool over time? Yesn) Y

It should en with 
INFO [PhantomJS 1.9.8 (Linux)]: Connected on socket oaZeY8ZORR6sNQ2sGwRk
PhantomJS 1.9.8 (Linux): Executed 3 of 3 SUCCESS (0.232 secs / 0.038 secs)


## Start the app  server 

Either stop the test tool (Ctrl-C) 
or open another command shell on you host, proceed to the directory where you've cloned the repository and open another ssh connection
$ cd BrickInventory/
$ vagrant ssh

'npm start' does not work inside the VM because it binds itself to localhost. Actually, the server does not complain, but you will not be able to access the process from the host.
Running http-server allows to change some options
The hostname thing gets the first interface in replacement of localhost. VM has currently only one interface and eth0 is usually the first one in list

$ http-server -a $( hostname -I | cut -f1 -d' ') -p 8000 -c-1

It should show (IP may be different on your box)
Starting up http-server, serving ./ on: http://10.0.2.15:8000
Hit CTRL-C to stop the server

Point your browser to http://localhost:8000/app/index.html (yes I know it's weird, vagrant did some black magic and forwarded ports seem to be on your host.

[[images/app-final.png]

If you changed the forwarded port during 'vagrant up', please change the port in the url accordingly.

## Sharing the app with other computers

The current box configuration does not allow incoming requests from other computers. 
In you want the app server to be visible, you must create a box connected to your local network.

Edit the Vagrantfile and add a public-network configuration. After a reload, this interface will show up as eth1. 
As there are many interfaces and the one you need is usually the second one, the trick to get the IP number in the http-server command line will not work anymore. You can set the -a value manually with the IP attached to eth1.


