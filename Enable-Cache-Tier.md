## Add the new OSDs to the cluster:

Add a new volume to each node of the cluster.

From the admin node, into the working directory (cd cluster-ceph), run these commands:
```
ceph-deploy osd create node-1:vdX
ceph-deploy osd create node-2:vdX
ceph-deploy osd create node-3:vdX
```

Replace `vdX` with the right device name.
 
## Setup the cache pool

1. Get the crush map 
    
    To get the CRUSH map for your cluster, execute the following:
    
    ```
    ceph osd getcrushmap -o {compiled-crushmap-filename}
    ```

1. decompile the crush map 
    
    To decompile a CRUSH map, execute the following:
    
    ```
    crushtool -d {compiled-crushmap-filename} -o {decompiled-crushmap-filename}
    ```

1. Modify the crush map
   ```
   root ssd {
        id -6
        alg straw
        hash 0
        item node-4 weight 4.00
   }
   rule ssd {
        ruleset 4
        type replicated
        min_size 0
        max_size 4
        step take ssd
        step chooseleaf firstn 0 type host
        step emit
   }
   ```
    
   Note: the ids of the added entities may be different - take care of replacing them in order to use unique ids inside the map.
   Now, you can apply the modified crush map

1. Compile the crush map
   ```
   crushtool -c {decompiled-crush-map-filename} -o {compiled-crush-map-filename}
   ```
1. Set the new crush map
   
   To set the CRUSH map for your cluster, execute the following:
   
   ```
   ceph osd setcrushmap -i  {compiled-crushmap-filename}
   ```

   Note: you can disable updating the crushmap on start of the daemon:
   ```
   [osd]
   osd crush update on start = false
   ```

   Check the cluster status:
   ```
   ceph status
   ceph osd tree
   ```

1. Create the pool 'ssdcache'
   
   Create the pool "ssdcache" and assign the rule "ssd_ruleset" to the pool:
   
   ```
   ceph osd pool create ssdcache <num_pg>
   ceph osd pool set ssdcache crush_ruleset <id>
   ```
   
   Check the results:
   ```
   ceph osd dump
   ```
   
1. Create the cache tier

   Associate a backing storage pool with a cache pool:
   ```
   ceph osd tier add {storagepool} {cachepool}
   ```
   Set the cache mode, execute the following:
   ```
   ceph osd tier cache-mode {cachepool} {cache-mode}
   ```
   Set overlay of the storage pool, so that all the IOs are now routing to the cache pool
   ```
   ceph osd tier set-overlay {storagepool} {cachepool}
   ```

1. Configure the cache tier
   There are several parameters which can be set to configure the sizing of the cache tier. ‘target_max_bytes’ and ‘target_max_objects’ are used to set the max size of the cache tier in bytes or in number of objects. When either of these is reached, the cache tier is ‘full’. ‘cache_target_dirty_ratio’ is used to control when to start the flush operation. When the percentage of dirty data in bytes or number of objects reaches this ratio, the tiering agent starts to do flush. This is the same for ‘cache_target_full_ratio’. But it is for evict operation.
   
   ```
   ceph osd pool set {cache-pool-name} target_max_bytes {#bytes}
   ceph osd pool set {cache-pool-name} target_max_objects {#objects}
   ceph osd pool set {cache-pool-name} cache_target_dirty_ratio {0.0..1.0}
   ceph osd pool set {cache-pool-name} cache_target_full_ratio {0.0..1.0}
   ```
   
   There are some other parameters for cache tiering, such as ‘cache_min_flush_age’ and ‘cache_min_evict_age’. These are not required settings. You can set them as needed.
