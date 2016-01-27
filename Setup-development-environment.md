## Setup development environment

### Introduction

This section will describe how to setup a development environment by Homestead. Homestead is an offical Vagrant box that provides you a Laravel development environment quickly.

### Install Virtualbox & Vagrant

We mentioned that Homestead is an Vagrant box previously. Since Vagrant helps you manage virtual machine, you must install Virtualbox or VMWare. 

The document will demonstrate on Virtualbox.

Please download [Virtualbox 5.X](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](https://www.vagrantup.com/downloads.html) for you operating system.

### Prerequirements

The development environment includes PHP 5.6 above or PHP 7, Git and Composer

#### Install Composer

On the terminal, use the following command is for installing Composer. Composer is a tool for managing PHP packages.

```sh
$ curl -sS https://getcomposer.org/installer | php
$ mv composer.phar /usr/local/bin/composer
```

#### Configure composer environment

Open the `~/.bash_profile` to add the following content:

```sh
export PATH="~/.composer/vendor/bin:$PATH" 
```

Reload the script

```sh
$ source ~/.bash_profile
```

### Install Homestead Vagrant Box

After installing Virtualbox and Vagrant, you have to download the Homestead Vagrant box. 

```sh
$ vagrant box add laravel/homestead
```

### Install Homestead tool

In your home directory, you need to clone the Hoemstead repository.

```sh
$ git clone https://github.com/laravel/homestead.git Homestead
```

Once you have cloned the repository into home directory, execute the script file in Homestead directory.

```sh
$ cd ~/Homestead
$ bash init.sh
```

```sh
$ composer global require laravel/homestead --dev
$ composer global install
```

### Configure Homestead

#### Generate and set SSH key

First, you can generate SSH key pair. Once you have generated a SSH key, configure the public key path in `Homestead.yml`.

```sh
$ ssh-keygen -t rsa -C "you@homestead"
```

#### Clone source code

Clone the forked repository into your local. 

```sh
$ cd ~
$ git clone git@github.com:USERNAME/VMS.git
```

#### Create a homestead.yaml

```sh
$ homestead make
```

It creates a `Homestead.yaml` file in the project. If you want to configure the Homestead, you have to edit the file.


#### Configure Nginx sites

Homestead also creates nginx sites by the `sites` property. The `sites` property allows you to easily map domain name to homestead virtual machine path.

```yaml
sites:
    - map: vms.app
      to: /home/vagrant/VMS/public
      hhvm: true
```

#### Set hosts file

If your operating system is Windows, the hosts file is located at `C:\Windows\System32\drivers\etc\hosts`. Other operating systems, eg. Mac or Linux, the file is located at `/etc/hosts`. Add a new line in hosts file:

```
192.168.10.10  vms.app
```

After setting the hosts file, make sure the `vms.app` domain name and IP are correct. Open your browser to access `http://vms.app`


### Launch Homestead

Once you have configured Homestead, you can launch homestead virtual machine in your project.

```sh
$ vagrant up
```

### Setup environment variables

*UNFINISH*

There is an example environment variables file, `.env.example` in root of the repository. You can copy it into a new file name and edit it.

```sh
$ cp .env.example .env
```

### Run database migrations

Once you have set the environment variables, you can migrate database in Homestead virtual machine.

```sh
$ sh scripts/deploy.sh
```
