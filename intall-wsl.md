# Install Linux Ubuntu on Windows using WSL
In this Guide, I'll tell you how to Install Linux (Ubuntu distribution) on Windows using WSL

## Step 1: Enable WSL 2

1. Opening Windows Powershell Terminal and Run as Administrator


2. Enable WSL
```
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart

dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

4. Run the WSL Installation Command:
```
wsl --set-default-version 2
wsl --install
```
* It may ask you to choose a username and password

3. Reboot Computer:

After the installation completes, you may need to reboot your computer

## Step 2: Install Ubuntu

1. Open Microsoft Store:

After restarting, open the Microsoft Store from the Start menu.

2. Search for Ubuntu:

In the Store, type "Ubuntu" in the search bar. You’ll see various versions like Ubuntu 20.04 LTS, Ubuntu 22.04 LTS, etc

3. Select and Install:

Click on the version you want to install, then click the Get or Install button

## Step 3: Set Up Ubuntu
1. Launch Ubuntu:

* Once installed, you can launch it directly by searching for "Ubuntu" in the Start menu
* The first time you launch Ubuntu, it will take a moment to set up. After that, you will be prompted to create a new `user` account and password

### Step 4: Install and Update Packages (aka Drivers)
1. Update and Upgrade default Packages
```
sudo apt update && sudo apt upgrade
```

2. Install more important packages
```
sudo apt install curl iptables build-essential git wget lz4 jq make gcc nano automake autoconf tmux htop nvme-cli pkg-config libssl-dev libleveldb-dev tar clang bsdmainutils ncdu unzip libleveldb-dev  -y
```

3. Install Build Essential
```
sudo apt install build-essential
```
4. Install Docker in the Ubuntu

i)  Set up the Docker apt repository.
```
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

```

```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

ii)  Install Docker dependencies
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
iii)  Run hello-world to verify installation
```
sudo docker run hello-world
```

You can also download Docker Desktop, keep it open when running docker commands.

