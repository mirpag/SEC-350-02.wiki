# Lab 2.1 - Syslog Organization on log01

### Tech Journal Updates
[VYOS documentation](https://www.github.com/mirpag/SEC-350-02/wiki/VYOS)
[rsyslog documentation](https://www.github.com/mirpag/SEC-350-02/wiki/syslog)

## How to turn on ssh and secure that ssh with rsa key based authentication.
`ssh-keygen -t rsa -C "sec350"`

*SCP the .pub key to the other machine*

`scp id_rsa.pub miranda@10.0.17.38:/home/miranda/.ssh/authorized_keys

## Difficulties
1. ssh key generation is done on vyos the same way as centos.
1. Users on vyos are created with admin privileges. The level command no longer exists on vyos.