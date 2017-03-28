# McAfee DXL - Fail2Ban

## Introduction

[Fail2Ban](https://www.fail2ban.org/wiki/index.php/Main_Page) is an intrusion prevention software that protects computer servers from brute-force attacks.
Fail2Ban operates by monitoring log files and running actions (scripts) based on them. It can ban any host IP address that makes more than a sort of number of login attempts.
It can perform multiple actions whenever an abusive IP address is detected like for example email notifications, run a script or any other user-defined action.

![Alt text](https://cloud.githubusercontent.com/assets/24607076/24403687/f156afc4-13b5-11e7-90bd-289a0352559d.png "Structure")

## Prerequisites

* Debian-Ubuntu GNU/Linux machine
* OpenDXL Framework [link](https://github.com/opendxl-community/OpenDXL-Framework)

## Setup

sudo install OpenSSH

> apt-get install openssh-server

Install Fail2Ban
> sudo apt-get update

> sudo apt-get install fail2ban

Test the DXL fabric sending and receiving DXL messages using the [OpenDXL Framework](https://github.com/filippostz/OpenDXL-Framework)

Set up the variables SERVICE_INPUT, TOPIC_INPUT and WRAPPER inside the script rxnservice.py

```
SERVICE_INPUT = "/banned"
TOPIC_INPUT = SERVICE_INPUT + "/ip"
FILTER = "clean"
WRAPPER = "event2file"
```
run the listener service
> python rxnservice.py

send the message **192.168.0.100**
> python txpublisher.py -t /banned/ip -p 192.168.0.100

## Configure Fail2Ban

In Debian and Ubuntu the jail.conf file enables Fail2ban SSH logs checks by default. To add a custom action called dxl-send,  create the jail.local file:

> cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

and edit the jail.local file adding the following lines
```
  [ssh]
  enabled  = true
  port     = ssh
  filter   = sshd
  logpath  = /var/log/auth.log
  maxretry = 1
  action = dxl-send
  ```

Define the action **dxl-send** creating a file called **dxl-send.conf** into **/etc/fail2ban/action.d/**
 
>vim.tiny /etc/fail2ban/action.d/dxl-send.conf
``` 
  # Fail2Ban configuration file
  [Definition]
  actionban = /usr/bin/python /path_script/txpublisher.py -t /test/badip -k badip -p <ip>
  [Init]
  init = 123
```
