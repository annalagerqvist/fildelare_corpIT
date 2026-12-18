## Creating three machines using Vagrant

### In Visual Studio Code I opened my github repo “fildelare_CorpIT” and created a new file “Vagrantfile” in which I wrote the code to create three machines in Oracle Linux 10 Virtual Box: one server and two clients. 

### Starting with vagrant configuration for Windows OS and specifying resources.

```bash
Vagrant.configure("2") do |config|
    config.vm.box = "oraclelinux/10"
    config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10.json"
    config.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
    end
```

### Then disabling the synced folder:

```bash
    config.vm.synced_folder ".", "/vagrant", disabled: true
```

### Then setting up three machines – one for server and two for clients. Each machine has a different IP address.

```bash
    config.vm.define "corpit-server-iac" do |s|
        s.vm.hostname = "corpit-server-iac"
        s.vm.network "private_network", ip: "192.168.56.10"
    end

    config.vm.define "corpit-client1-iac" do |s|
        s.vm.hostname = "corpit-client1-iac"
        s.vm.network "private_network", ip: "192.168.56.20"
    end

    config.vm.define "corpit-client2-iac" do |s|
        s.vm.hostname = "corpit-client2-iac"
        s.vm.network "private_network", ip: "192.168.56.30"
    end

end
```

### To set up machine run in the terminal: 

```bash
vagrant up
```

### It is possible to ssh to each machine in the terminal:

```bash
vagrant ssh <machine_name>
```
