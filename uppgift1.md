## NFS Server and Two Clients – Manual Configuration

### 1.	First I manually created a new VM in VB called “Serv_CorpIT” + set up ssh + generated public key for it.

### 2.	Then I copied this VM two times into 2 separated machines.

```bash
VBoxManage clonevm "Serv_CorpIT" --name "Client1_CorpIT" –register
VBoxManage clonevm "Serv_CorpIT" --name "Client2_CorpIT" –register
```

### 3.	I added all three machines on my host computer into 

```bash
vim ~/.ssh/config
```

```bash
Host Serv_CorpIT
    HostName 192.168.1.114
    User annalagecorpit
    Port 22
Host Client1_CorpIT
    HostName 192.168.1.112
    User annalagecorpit
    Port 22
Host Client2_CorpIT
    HostName 192.168.1.110
    User annalagecorpit
    Port 22
```

### 4.	I have optimized all machines to make them weak:

```bash
VBoxManage modifyvm <machine_name> --memory 1024 --cpus 1 --vram 16 
VBoxManage modifyvm <machine_name> --graphicscontroller vmsvga --accelerate3d off
```

Then I started them
```bash
VBoxManage startvm <machine_name> --type headless
```

And disabled the graphical environment in each one of them:
```bash
sudo systemctl set-default multi-user.target
```

### 5.	I installed and configured NFS server on “Serv_CorpIT” machine:

```bash
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server
```

Created shared directory:
```bash
sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share
```

Configured access for both clients in
```bash
sudo vim /etc/exports
```

```bash
/srv/nfs/share 192.168.1.112/24(rw,sync,no_subtree_check)
/srv/nfs/share 192.168.1.110/24(rw,sync,no_subtree_check)
```

Apply and verify:
```bash
sudo exportfs -ra
sudo exportfs -v
```

Set up firewall for NFS traffic:
```bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd –reload
```

### 6.	I configured both NFS Clients the same way:

```bash
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nfs/share
sudo mount -t nfs 192.168.1.114:/srv/nfs/share /mnt/nfs/share
```

 Then inside:
```bash
sudo vim /etc/fstab
```

I added the server:
```bash
192.168.1.114:/srv/nfs/share /mnt/nfs/share nfs defaults,_netdev 0 0
```

### 7.	Testing the shared Directory
I have ssh into all three machines and created a file 

-	in client 1: 
```bash
touch /mnt/nfs/share/from_client1.txt
```

-	in client 2: 
```bash
touch /mnt/nfs/share/from_client2.txt
```

-	in server:
```bash
touch /srv/nfs/share/from_server.txt
```

All three files should be visible in every machine in shared directory.

