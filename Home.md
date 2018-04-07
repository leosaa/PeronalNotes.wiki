# Bootstrap Centos 6 Base
## install additional progs
```
yum -y install vim lsof xfsprogs
```
## move var to a new partition, ie /mnt
```
(cd /var && tar cf - . ) | (cd /mnt && tar xvfp -)
```