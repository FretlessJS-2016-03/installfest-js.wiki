Welcome to the installfest-js wiki!


## Vocab

**Vagrant Box**: A VM of a base installation of an Operating System.
**Provider**: The VM software used to manage the Vagrant box—in our case, VirtualBox.
**Provisioners**: Tools for setting up the virtual server with necessary software and to perform other tasks on the existing VM.
**Vagrantfile**: Configuration for a Vagrant box.

## VirtualBox

[Download VirtualBox](https://www.virtualbox.org/wiki/Downloads)


* [VirtualBox for Mac (direct download)](http://download.virtualbox.org/virtualbox/5.0.16/VirtualBox-5.0.16-105871-OSX.dmg)
* [VirtualBox for Windows (direct download)](http://download.virtualbox.org/virtualbox/5.0.16/VirtualBox-5.0.16-105871-Win.exe)
* [VirtualBox for Linux](https://www.virtualbox.org/wiki/Linux_Downloads). Be sure to get the appropriate build for your Linux distribution. For Ubuntu 15.10 ("Wily"):
  * Download: `wget http://download.virtualbox.org/virtualbox/5.0.16/virtualbox-5.0_5.0.16-105871~Ubuntu~wily_amd64.deb`
  * Install: `sudo dpkg -i virtualbox-5.0_5.0.16-105871~Ubuntu~wily_amd64.deb`

Follow the installation instructions for VirtualBox.

## Vagrant

[Download Vagrant](https://www.vagrantup.com/downloads.html)

* [Vagrant for Mac (direct download)](https://releases.hashicorp.com/vagrant/1.8.1/vagrant_1.8.1.dmg)
* [Vagrant for Windows (direct download)](https://releases.hashicorp.com/vagrant/1.8.1/vagrant_1.8.1.msi)
* Vagrant for Linux (Debian, Ubuntu)
  * Download: `wget https://releases.hashicorp.com/vagrant/1.8.1/vagrant_1.8.1_x86_64.deb`
  * Install: `sudo dpkg -i vagrant_1.8.1_x86_64.deb`

## Getting Started

Create a new VM using the box `dstrus/jsbox` as the source.

```shell
$ vagrant init dstrus/jsbox
```

output:
```
A `Vagrantfile` has been placed in this directory. You are now
ready to `vagrant up` your first virtual environment! Please read
the comments in the Vagrantfile as well as documentation on
`vagrantup.com` for more information on using Vagrant.
```

```shell
$ vagrant up --provider virtualbox
```

May take awhile to download.

```shell
$ vagrant ssh
```

_Guest_ OS:
```shell
% ls /vagrant # Expected output: `Vagrantfile`
% vim /vagrant/Vagrantfile
```

Add these lines to setup port forwarding:
```ruby
config.vm.network "forwarded_port", guest: 3030, host: 3030
config.vm.network "forwarded_port", guest: 8080, host: 8080
```

Create a private network using DHCP:
```ruby
  config.vm.network "private_network", type: "dhcp"
```

## Git
```shell
% sudo apt-get install git
% git config --global user.name "Your Full Name"
% git config --global user.email "your_email@example.com"
% git config --global push.default simple
```

## SSH
```shell
# Generate an SSH key on the VM
% ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
# Press Enter when prompted

# Add your SSH key to the ssh-agent
% ssh-add ~/.ssh/id_rsa
```

Add the new SSH key to your GitHub account.
```shell
% cat ~/.ssh/id_rsa.pub
# Copy and paste the output to a new key entry on GitHub.
```

Test your SSH key with GitHub:
```shell
% ssh -T git@github.com
```

You may be prompted with something like this, as it's the first time you've tried connecting to GitHub from the VM:
```shell
The authenticity of host 'github.com (192.30.252.130)' can't be established.
RSA key fingerprint is 16:27:ac:a5:76:28:2d:36:63:1b:56:4d:eb:df:a6:48.
Are you sure you want to continue connecting (yes/no)?
```

Type `yes` and press `Enter`.

If all is well, you'll see output like the following:
```shell
Hi [username]! You've successfully authenticated, but GitHub does not provide shell access.
```

## NodeJS
```
% sudo add-apt-repository ppa:chris-lea/node.js
% sudo apt-get update
% sudo apt-get install nodejs
% sudo npm install -g bower
% node
  > process.exit()
```

## MongoDB
```shell
% sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
% echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
% sudo apt-get update
% sudo apt-get install -y mongodb-org
% mongo
  > db.version() # expected output: `2.6.11`
  > exit
```

## ZSH
```shell
% zsh --version
% sudo apt-get install zsh
% chsh -s $(which zsh)
```

Enter password, probably "vagrant".
Log out and back in.

## Oh-My-ZSH (optional, but awesome)
```shell
% sh -c "$(wget https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh -O -)"
% cd .oh-my-zsh/custom/
% git clone https://github.com/bhilburn/powerlevel9k.git
% ~/.oh-my-zsh/custom/themes/powerlevel9k
% vim ~/.zshrc # set theme to `ZSH_THEME="powerlevel9k/powerlevel9k"``
% exit
% zsh
```

Install Powerline patched font and set it as the font for your terminal emulator.
[Powerline fonts installation instructions](https://powerline.readthedocs.org/en/latest/installation/linux.html#fonts-installation)

OR

add this to .zshrc:
```shell
POWERLEVEL9K_MODE='compatible'
```

## Vagrant Sharing

[https://www.vagrantup.com/docs/getting-started/share.html](https://www.vagrantup.com/docs/getting-started/share.html)


## Package the Box

```shell
$ vagrant package --output jsbox.box
```


## Errors

[Remote connection disconnect...](http://stackoverflow.com/questions/22575261/vagrant-stuck-connection-timeout-retrying)
