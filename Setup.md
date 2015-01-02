This page explains how to download the projet and setup the vagrant box with the dev environment.

## Prerequisites

- Vagrant
- VM provider - tested on VirtualBox
- for Windows msysgit or another way to provide a bash shell and the ssh executable
- a text editor

## Get the project 

```bash
$ git clone git@github.com:cfalguiere/BrickInventory.git
$ cd BrickInventory/
```
## Overview of the system with host and guest 

[[images/setup.png]]

## Set up the Ubuntu box
```bash
$ vagrant up 
```
Wait until everything is downloaded

If Vagrant compains about port 8000 being already in use, change the port 8000 forwarding in Vagrantfile 

For instance   
```bash
config.vm.network "forwarded_port", guest: 8000, host: 18000
```
Do not change the guest port

## Run the tests
```bash
$ vagrant ssh
```
You're into the VM. 

All files lying in the directory where you ran vagrant up are available at /vagrant.

```bash
$ cd /vagrant/brickInventory 
$ npm test
```
Wait until everything is downloaded. 

I could not get rid of this request. Reply whatever is your choice.

[?] May bower anonymously report usage statistics to improve the tool over time? Yesn) Y

When the process is done, it should show
```
INFO [PhantomJS 1.9.8 (Linux)]: Connected on socket oaZeY8ZORR6sNQ2sGwRk
PhantomJS 1.9.8 (Linux): Executed 3 of 3 SUCCESS (0.232 secs / 0.038 secs)
```

## Start the app  server in development mode

Either stop the test tool (Ctrl-C) 

or open another command shell on you host, proceed to the directory where you've cloned the repository and open another ssh connection
```bash
$ cd BrickInventory/
$ vagrant ssh
```
Usual way to start the server is 'npm start'. But it would not work inside the VM because start is a wrapper for http-server and http-server binds itself to localhost. The server does not complain actually and pages are visible locally, but you will not be able to access the server's pages from a browser running on the host.

Running http-server directly allows to change some options.
```bash
$ http-server -a $( hostname -I | cut -f1 -d' ') -p 8000 -c-1
```
The hostname thing gets the first interface in replacement of localhost. VM has currently only one interface and eth0 is usually the first one in list

It should show the lines below (IP may be different on your box)
```
Starting up http-server, serving ./ on: http://10.0.2.15:8000
Hit CTRL-C to stop the server
```
&nbsp;

You may also want to change the command aliased by *start* or add a new comman *start-eth0* in the file package.json located at the root of the projet and go on using *npm start* or using *npm run start-eth0*.

## Visit the app

Point your browser to http://localhost:8000/app/index.html 

Please note that the server is *localhost*. I agree it's weird. Vagrant did some black magic and forwarded port seems to be on your host.

Your browser should display this page

[[images/app-final.png]]

If you changed the forwarded port during 'vagrant up', please change the port in the url accordingly.

## Sharing the app with other computers

The current box configuration does not allow incoming requests from other computers. 

In you want the app server to be visible, you must create a box connected to your local network.

Edit the Vagrantfile and add a public-network configuration. After a reload, this interface will show up as eth1. 
As there are many interfaces and the one you need is usually the second one, the trick to get the IP number in the http-server command line will not work anymore. You can set the -a value manually with the IP attached to eth1.


