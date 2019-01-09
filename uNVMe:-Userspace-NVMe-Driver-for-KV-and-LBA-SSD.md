uNVMe, userspace NVMe device driver, is geared to serve KV SSD as well as LBA SSD.

![Why Userspace Driver](images/why_userspace_driver.png)
To take the advantages of user space driver, uNVMe has designed and implemented as extension of <i>Intel DPDK/SPDK</i>, 
and further provides additional customer values below.
  - <code> Sophisticated means to tune host cpu and memory resource usage. </code>
  - <code> Handles diverse IO characteristics out of real world application such as async IO and queue sharing. </code>
  - <code> APIs for easier application integration by abstracting NVMe protocol and hugepage memory nature. </code>
  - <code> APIs and BM Tools compatible with both KV and LBA SSD such as fio engine. </code>

Please take a look below documents for details of OpenMPDK-uNVMe
<br>
    - <code><a href="https://github.com/OpenMPDK/uNVMe/blob/master/doc/uNVMe2.0_SDK_Evaluation_Guide_v1.2.pdf">uNVMe2.0_SDK_Evaluation_Guide_v1.2.pdf</a></code>
<br>
    - <code><a href="https://github.com/OpenMPDK/uNVMe/blob/master/doc/uNVMe2.0_SDK_Programming_Guide_v1.2.pdf">uNVMe2.0_SDK_Programming_Guide_v1.2.pdf</a></code>
<br>
    - <code><a href="https://github.com/OpenMPDK/uNVMe/blob/master/doc/uNVMe2.0_as_kv_user_space_driver.pdf">uNVMe2.0_as_kv_user_space_driver.pdf</a></code>
<br>
    - <code><a href="https://github.com/OpenMPDK/uNVMe/blob/master/doc/uNVMe2.0_Blobfs.pdf">uuNVMe2.0_Blobfs.pdf</a></code>

<br>
uNVMe is one of components of the KV SSD host software.
<br>
Please refer to <code><a href="https://github.com/OpenMPDK/KVSSD">https://github.com/OpenMPDK/KVSSD</a></code> for all the KV host software components.

 
