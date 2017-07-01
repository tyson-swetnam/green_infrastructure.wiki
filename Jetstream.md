# Jetstream

Instructions for starting a virtual machine on [Jetstream Cloud](https://iujetstream.atlassian.net/wiki/display/JWT/Launching+your+VM)

1) Log into [Jetstream Cloud](use.jetstream-cloud.org) - authenticate using your XSEDE profile.

2) Create a 'Project' and give it a name and description - the description can be long.

3) Create an 'Instance', 

* select the size (for doing GIS work a `m1` medium to `l1` large should be sufficient)

* Provider doesn't matter - but pay attention to where you typically launch VMs from (TACC or IU) - as you will not be able to move volumes around.

* For GIS work you should go with an [Ubuntu 14](https://use.jetstream-cloud.org/application/images/54) or [16 image](https://use.jetstream-cloud.org/application/images/107).

* The [Matlab image](https://use.jetstream-cloud.org/application/images/319) that is built on JS is in Centos6 (another version of Linux).

4) Create a 'Volume'

* If you require more storage than is available on the VM, create a volume with an appropriate size and attach it to your VM.

5) Open the 'Web Shell'

You're going to be working on the command line interface (CLI) - get used to it.

* First thing, let's update the VM

    * If you're using Ubuntu, type `sudo apt-get update` into the Web Shell.

    * If you're using Centos, type `sudo yum update` into the Web Shell.


6) Install Docker

Type 

```
ezd
```

* JS images all come with an Ansible installation program called `ez` which includes Docker, Singularity, and Anaconda/Jupyter/R.

* Type `ez` into the CLI and you will see the instructions for installing separate packages

7) Install Anaconda (Jupyter and R)

This script will install Jupyter with Python 3 and R kernels

```
ezj -3 -R
```

## Extras

* Changing ownership of directories

You may find that packages will not install because you do not have root access to them - this is the case with the Anaconda install of R and Jupter onto the `/opt` or `/home` directory which are owned by `root`.

You can correct this problem by changing the ownership of the directory to your username.

The `-R` command will recursively change the ownership of the folders in the subdirectories

```
sudo chown $USER:$USER /directory/you/want/to/change -R
```

* Install [R and R-essentials](https://docs.continuum.io/anaconda/user-guide/tasks/use-r-language)

```
conda install -c r r-essentials
```

* Install [Jupyter Lab](https://github.com/jupyterlab/jupyterlab#jupyterlab)

```
conda install -c conda-forge jupyterlab
```

* Running Docker w/o sudo

```
groupadd docker
```
```
sudo usermod -aG docker $USER
```

* Install Docker Compose

```
sudo pip install docker-compose
```

# Ready, set, go!

At this point you're ready to start working with Docker containers on the VM. 

* [PDAL](https://github.com/tyson-swetnam/green_infrastructure/wiki/PDAL)


## Resetting user passwords or creating new users

You should reset the password for the `user_name` and `root`:

```
sudo passwd <user_name here>
```
To add a `new_user_name`:

```
sudo adduser <new_user_name>
```
Logging in as the ```root``` super user you can give the new user ```sudo``` priveleges

``` 
su 
```

On CentOS:
```
usermod -aG wheel <new_user_name>
```

On Ubuntu:
```
usermod -aG sudo <new_user_name> 
```


