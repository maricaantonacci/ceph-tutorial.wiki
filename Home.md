Welcome to the ceph-tutorial wiki!

Installation Roadmap:


On each node   
1. create the user `ceph-deploy`   
2. edit the file /etc/hosts:  
    ```
    x.x.x.x node-1
    y.y.y.y node-2
    ....   
    ```  
3. configure passwordless login for the user ceph-deploy

On the admin node:
```
wget -q -O- 'https://download.ceph.com/keys/release.asc' | sudo apt-key add -
echo deb http://download.ceph.com/debian-infernalis/ $(lsb_release -sc) main | sudo tee /etc/apt/sources.list.d/ceph.list
echo deb http://download.ceph.com/debian-giant/ $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list.d/ceph.list
sudo apt-get -qqy update && sudo apt-get install -qqy ntp ceph-deploy
```

```
mkdir cluster
cd cluster
```

```
ceph-deploy new <mon>
```
Add the following line in ceph.conf [global]:
```
osd pool default size = 3
```
Install ceph:
```
for i in {1..3}; do ceph-deploy install --release infernalis ceph-node-$i; done
```

Add the initial monitor(s) and gather the keys:
```
ceph-deploy mon create-initial
```

```
ceph-deploy@ceph-node-0:~/cluster-ceph$ ll
total 188
drwxrwxr-x 2 ceph-deploy ceph-deploy   4096 Dec  7 23:23 ./
drwxr-xr-x 5 ceph-deploy ceph-deploy   4096 Dec  7 22:41 ../
-rw------- 1 ceph-deploy ceph-deploy     71 Dec  7 23:23 ceph.bootstrap-mds.keyring
-rw------- 1 ceph-deploy ceph-deploy     71 Dec  7 23:23 ceph.bootstrap-osd.keyring
-rw------- 1 ceph-deploy ceph-deploy     71 Dec  7 23:23 ceph.bootstrap-rgw.keyring
-rw------- 1 ceph-deploy ceph-deploy     63 Dec  7 23:21 ceph.client.admin.keyring
-rw-rw-r-- 1 ceph-deploy ceph-deploy    260 Dec  7 22:29 ceph.conf
-rw-rw-r-- 1 ceph-deploy ceph-deploy 151132 Dec  7 23:23 ceph.log
-rw------- 1 ceph-deploy ceph-deploy     73 Dec  7 22:28 ceph.mon.keyring
-rw-r--r-- 1 root        root          1645 Dec  7 22:30 release.asc
```

```
for i in {1..3}; do ceph-deploy disk list ceph-node-$i; done
for i in {1..3}; do ceph-deploy osd create ceph-node-$i:vdb; done
```

```
for i in {0..3}; do ceph-deploy admin ceph-node-$i; done
```

Ensure that you have the correct permissions for the ceph.client.admin.keyring.
```
sudo chmod +r /etc/ceph/ceph.client.admin.keyring
```

Install the RADOS GW:
```
ceph-deploy rgw create ceph-node-0
```
