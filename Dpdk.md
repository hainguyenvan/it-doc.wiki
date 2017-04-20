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
```