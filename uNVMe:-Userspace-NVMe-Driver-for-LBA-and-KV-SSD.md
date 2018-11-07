uNVMe, userspace NVMe Device Driver, is geared to serve LBA and KV SSD.

To take advantage of user space driver, uNVMe has designed and implemented as extension of Intel DPDK/SPDK, 
and further provides additional customer values below.
  - Provides sophisticated means to tune host cpu and memory resource usage.
  - Handles diverse IO characteristics out of real world application such as async IO and queue sharing.
  - Provide APIs for an application to easier integration by abstracting NVMe protocol and hugepage memory nature.

Please take into links below for details of OpenMPDK-uNVMe 
    - <a href="https://github.com/OpenMPDK/uNVMe/blob/master/doc/uNVMe2.0_SDK_Evaluation_Guide_v1.1.pdf">uNVMe2.0_SDK_Evaluation_Guide_v1.1.pdf</a>
    - <a href="https://github.com/OpenMPDK/uNVMe/blob/master/doc/uNVMe2.0_SDK_Programming_Guide_v1.1.pdf">uNVMe2.0_SDK_Programming_Guide_v1.1.pdf</a>
    - <a href="https://github.com/OpenMPDK/uNVMe/blob/master/doc/uNVMe2.0_as_kv_user_space_driver.pdf">uNVMe2.0_as_kv_user_space_driver.pdf</a>

uNVMe is provided as one of component of the KV host software.
please refer to https://github.com/OpenMPDK/KVSSD for all of KV SSD host software.

 
