## Linux 2 Lab

This Lab contains two assignments. The first demonstrates NFS file sharing between a server and two clients. The second demonstrates how to set up three Oracle Linux virtual machines in Virtual Box using Vagrant.

### Uppgift 1 – setting up manually NFS Server and Clients

Created three virtual machines:
•	One NFS server
•	Two clients
Configured an NFS server to provide a shared directory accessible by both clients.
The shared folder is mounted automatically on both clients after reboot.

Documentation: uppgift1.md

This is how file sharing works:
![File sharing](screenshots/file_sharing.png)

### Uppgift 2 – Vagrant

Created three Oracle Linux 10 virtual machines in Virtual Box using Vagrant:

•	corpit-server-iac – Server (192.168.56.10)
•	corpit-client1-iac – Client 1 (192.168.56.20)
•	corpit-client2-iac – Client 2 (192.168.56.30)

Configured static IP addresses, hostnames, memory and CPU resources for each virtual machine.
Used vagrant up to create and start all three machines and vagrant ssh to connect to them.

Documentation: uppgift2.md

Vagrantfile:
![Vagrantfile](screenshots/Vagrantfile.png)

Machines running:
![Vagrant_status](screenshots/vagrant_status.png)

SSH to machines through vagrant:
![SSH_server](screenshots/vagrant_ssh_server.png)
![SSH_client1](screenshots/vagrant_ssh_client1.png)
![SSH_client2](screenshots/vagrant_ssh_client2.png)


