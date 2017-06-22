## Cài đặt DPDK
+ Set up **hugepages**
```
# echo 500 > /proc/sys/vm/nr_hugepages
```
+ Cài đặt
```
$ export RTE_SDK=/home/admin1/Desktop/dpdk-2.2.0
$ export RTE_TARGET=x86_64-native-linuxapp-gcc

DPDK 2.2.0 installation
-----------------------
$ git clone http://dpdk.org/git/dpdk
$ cd dpdk
$ git checkout v2.2.0
$ make install T=$RTE_TARGET
```
+ Chạy **HelloWorld**
```
$ cd DPDK_ROOT/examples/helloworld
# RTE_SDK=DPDK_ROOT make
# ./build/helloworld
```

## Note
+ Ddpk hỗ trợ **Kernel version >= 2.6.34** : http://dpdk.org/doc/guides/linux_gsg/sys_reqs.html
+ Khi cài Dpdk trên CentOS xét *CONFIG_RTE_KNI_KMOD=n*
```
$ cd DPDK_ROOT/config
set CONFIG_RTE_KNI_KMOD=n
```
+ **[FIx error](http://stackoverflow.com/questions/19077996/how-to-run-intel-dpdk-application-in-a-virtual-machine)**
```
EAL: Detected lcore 0 as core 0 on socket 0
EAL: Support maximum 128 logical core(s) by configuration.
EAL: Detected 1 lcore(s)
EAL: No free hugepages reported in hugepages-1048576kB
EAL: 363 hugepages of size 2097152 reserved, but no mounted hugetlbfs found for that size
PANIC in rte_eal_init():
Cannot get hugepage information
6: [./build/helloworld() [0x42b4d3]]
5: [/lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0xf5) [0x7fc724d7ff45]]
4: [./build/helloworld(main+0x6) [0x42a036]]
3: [./build/helloworld(rte_eal_init+0xc43) [0x48a383]]
2: [./build/helloworld(__rte_panic+0xc9) [0x424b0d]]
1: [./build/helloworld(rte_dump_stack+0x1a) [0x49117a]]
Aborted (core dumped)

Fix bug

$ mkdir -p /mnt/huge
$ mount -t hugetlbfs nodev /mnt/huge
# echo 64 > /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages
```

## Tham khảo
+ https://www.slideshare.net/hisaki/intel-dpdk-step-by-step-instructions
+ http://www.cloud-rocket.com/2014/02/installing-intel-dpdk-ubuntu/