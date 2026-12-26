# Project Bruce – Network Architecture

## Local VMware Lab

```text
Kali Linux VM
192.168.218.129
       |
       | SSH (TCP 22, key authentication)
       v
Ubuntu Server VM
192.168.218.135
       |
       +-- UFW: SSH allowed from Kali IP
       +-- OpenSSH: root and password login disabled
       +-- Fail2Ban: SSH jail active
       +-- Security logs: systemd journal
