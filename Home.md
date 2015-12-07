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
