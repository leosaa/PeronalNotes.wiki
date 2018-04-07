# Bootstrap Centos 6 Base

## install additional progs
```
yum -y install vim lsof xfsprogs
```
## Disable selinux
```
setenforce 0
sed -i 's/SELINUX=enforcing/SELINUX=disabled/' /etc/sysconfig/selinux
```
## Change hostname
sed -i 's/HOSTNAME=localhost.localdomain/HOSTNAME=ppfe02/'

## I like whole directory in my prompt
```
sed -i 's/\\W\]/\\w\]/' /etc/bashrc
```

## Move var to a new partition, ie /mnt
```
mkfs.xfs /dev/xvdf1
mount /dev/xvdf1 /mnt
(cd /var && tar cf - . ) | (cd /mnt && tar xvfp -)
UUID=$(xfs_admin -u /dev/xvdf1  | tr -d " ")
echo "$UUID /var xfs defaults 0 0 " >> /etc/fstab
mv /var /var-old
mkdir /var
mount /var
```