# CyberDuck

You can move files from your local machine - if you're running Windows or Mac OS X with a handy little program called [CyberDuck](https://cyberduck.io/).

You can connect CyberDuck to any VM by using its IP address and your Jetstream Username and password, or your CyVerse Username and Password, if you're running the VM on CyVerse original Atmosphere or you want to connect to your CyVerse DataStore.

# iCommands

iCommands is a command line interface (CLI) system that runs iRODs (the same program CyberDuck is built on.

If you want to move files from your CyVerse DataStore to a JS VM, you'll need to use iCommands.

**Task:** If iCommands are already installed on the VM skip this step. If not, install [iCommands](https://pods.iplantcollaborative.org/wiki/display/DS/Setting+Up+iCommands) for CyVerse.

Initialize iCommands

```
iinit
```

Enter your CyVerse information 

*Note: As of 6/2017 the CyVerse Datastore still uses an `iplant` zone.*

```
Enter the host name (DNS) of the server to connect to: data.cyverse.org
Enter the port number: 1247
Enter your irods user name: Your_CyVerse_User_Name
Enter your irods zone: iplant
Those values will be added to your environment file (for use by
other iCommands) if the login succeeds.

Enter your current iRODS password:
```

You should now be able to access your DataStore over the CLI from the VM.

```
ils
```

To download files or folders from the DataStore:

```
iget -KPbrv /iplant/home/your_username/your/directory/of/interest
```

```
iget -KPrv /iplant/home/your_username/your/directory/of/interest/file.las
```

To upload files or folders to the DataStore:

```
iput -KPbrv /iplant/home/your_username/your/directory/of/interest
```

```
iput -KPrv /iplant/home/your_username/your/directory/of/interest/file.las
```