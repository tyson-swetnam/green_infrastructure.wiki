To move large files we are using iRODS. 

The project data are currently hosted on the CyVerse DataStore.

[Using iCommands](https://pods.iplantcollaborative.org/wiki/display/DS/Using+iCommands)

[Setting up iCommands](https://pods.iplantcollaborative.org/wiki/display/DS/Setting+Up+iCommands)

```
tswetnam@tswetnam:~$ cd Downloads/
tswetnam@tswetnam:~/Downloads$ iget -KPQrv /iplant/home/kaylapope/GIS/2008_tree/2008TreeLocationEstimates.gdb.zip
0/1 -  0.00% of files done   0.000/3087.543 MB -  0.00% of file sizes done
Processing 2008TreeLocationEstimates.gdb.zip - 3087.543 MB   2017-06-16.12:45:33
2008TreeLocationEstimates.gdb.zip - 519.988/3087.543 MB - 16.84% done   2017-06-16.12:45:42
2008TreeLocationEstimates.gdb.zip - 839.981/3087.543 MB - 27.21% done   2017-06-16.12:45:47
2008TreeLocationEstimates.gdb.zip - 1519.965/3087.543 MB - 49.23% done   2017-06-16.12:45:53
2008TreeLocationEstimates.gdb.zip - 2119.951/3087.543 MB - 68.66% done   2017-06-16.12:45:59
2008TreeLocationEstimates.gdb.zip - 2684.818/3087.543 MB - 86.96% done   2017-06-16.12:46:04
2008TreeLocationEstimates.gdb.zip - 3087.543/3087.543 MB - 100.00% done   2017-06-16.12:46:06
   2008TreeLocationEstimates    3087.543 MB | 37.687 sec | 16 thr | 81.925 MB/s
tswetnam@tswetnam:~/Downloads$ 
```
