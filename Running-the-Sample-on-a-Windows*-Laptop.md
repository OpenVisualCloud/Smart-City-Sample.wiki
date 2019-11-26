The tutorial works through the steps to run the Open Visual Cloud Smart-City sample under a Linux* VM on your laptop. The Microsoft Windows 10 Hyper-V is used to launch a Linux VM. Most of the steps apply to other Open Visual Cloud samples as well. The tutorial is tested with Microsoft Windows 10 v1809 build 17763.   

### Enabling Hyper-V and Installing Linux VM

- Follow the [instructions](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v) to enable Hyper-V. A restart is needed to complete the Hyper-V setup.  
- Launch the Hyper-V Manager and select to Quick Create Ubuntu 18.04 LTS.  

[![Hyper-V Create Linux VM](images/create-vm.png)]

- After the setup, click Connect to launch the VM and go through the Linux setup. You will end up with a running Linux Ubuntu 18.04 LTS distribution.  
- The default VM disk size is about 12GB. We need to add additional disk space to the VM to be useful. Go to Hyper-V Manager and select to edit the Ubuntu 18.04 LTS settings. Click on the SCSI Controllers and then Add Hard Drive. Create a virtual hard drive of about 128GB.  

[![Hyper-V Create Disk](images/create-disk.png)]
 
### Setting up Linux

Login to the Linux VM, and right click to Open Terminal. We will need to perform the following Linux setup: 

- Partition, format and mount the newly added data disk:  

```bash
printf "n\np\n1\n\n\nw" | sudo fdisk /dev/sdb
printf "\n\n" | sudo mkfs.ext4 /dev/sdb1
sudo mkdir -p /mnt/dockerdisk
echo "/dev/sdb1 /mnt/dockerdisk ext4 defaults 0 0" | sudo tee -a /etc/fstab
sudo mount -a
```

- If you are behind a firewall, we need to configure the proxy settings as follows (replacing the text with your proxy settings):  

```bash
export http_proxy=”your proxy setting”
export https_proxy=”your proxy setting”
export no_proxy=”your proxy setting”
printf "http_proxy=\"$http_proxy\"\nhttps_proxy=\"$https_proxy\"\nno_proxy=\"$no_proxy\"\n" | sudo tee -a /etc/environment
printf "Acquire::http::Proxy \"$http_proxy\";\n" | sudo tee -a /etc/apt/apt.conf.d/proxy.conf
```
 
- Patch a xrdp bug in Ubuntu 18.04 LTS to properly populate system variables as follows:  

```bash
sudo sed -i '2s/^/session required pam_env.so readenv=1 envfile=\/etc\/environment\nsession required pam_env.so readenv=1 envfile=\/etc\/default\/locale\n/' /etc/pam.d/xrdp-sesman
```
 
- Find out your Linux VM IP address:  

```bash
hostname -I
```

There might be multiple IP addresses at the output (something like 172.17.240.119.) Usually the first one is the external IP address.

### Installing Docker Engine

- Follow the [instructions](https://docs.docker.com/install/linux/docker-ce/ubuntu/) to install the docker engine. The instructions are summarized as follows:  

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg-agent software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add –
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
sudo usermod -aG docker $USER
```

At this time, you need to log out and re-login to allow the permission to take effect.

- Setup the docker firewall proxy as follows if you are behind a firewall:  

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d       
printf "[Service]\nEnvironment=\"HTTPS_PROXY=$https_proxy\" \"NO_PROXY=$no_proxy\"\n" | sudo tee /etc/systemd/system/docker.service.d/proxy.conf       
sudo systemctl daemon-reload          
sudo systemctl restart docker
```

- Finally configure the docker engine to use the data disk as follows:  

```bash
echo '{"exec-opts":["native.cgroupdriver=systemd"],"graph":"/mnt/dockerdisk"}' | sudo tee -a /etc/docker/daemon.json
sudo systemctl restart docker
```
 
### Building and Running the Sample

- Install prerequisite software and setup docker-swarm:   

```bash
sudo apt-get install -y cmake m4
docker swarm init
```
 
- Clone and build the Smart-City sample as follows:   

```bash
git clone https://github.com/OpenVisualCloud/Smart-City-Sample.git
cd Smart-City-Sample
mkdir build
cd build
cmake -DNANALYTICS=1 ..
make
```
 
The ```cmake``` option ```NANALYTICS=1``` runs a single analytics instance on the laptop. Adjust as needed if you got a powerful laptop. 

- Run the sample  

```bash
make start_docker_swarm
```
 
- Go back to Windows. Launch your Windows browser and points ```https://linux-vm-ip-address```. See the [Setting up Linux](#setting-up-linux) section for how to retrieve the Linux VM IP address. You should see the sample UI. If you see a browser warning about self-signed certificate, please accept it.

