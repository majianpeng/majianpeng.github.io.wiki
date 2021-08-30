# deidecode -type 9
# `domain:bus:device.func`
   * domain:domains are numbered from 0 to ffff
   * bus: 0 to ff
   * device: 0 to 1f
   * functiin: 0 to 7
# lspci
## -PP : Identify PCI devices by path through each bridge, showing the bus number as well as the device number.
## 设备的带宽，已经目前连接的带宽
### LnkCap2: Supported Link Speeds: 2.5-16GT/s
   设备支持的PCIE1-4.
### case1
  LnkCap: Port #4, Speed 8GT/s, Width x1, ASPM not supported  
  LnkSta: Speed 5GT/s (downgraded), Width x1 (ok)
* 设备应该用PCIE 3.但是实际接到PCIE 2
### case 2
  LnkCap: Port #11, Speed 8GT/s, Width x4, ASPM L1, Exit Latency L1 <16us  
  LnkSta: Speed 2.5GT/s (downgraded), Width x0 (downgraded)
### case 3
  LnkCap: Port #13, Speed 16GT/s, Width x16, ASPM not supported  
  LnkSta: Speed 8GT/s (downgraded), Width x4 (downgraded)
# 如何看双scoket　CPU 的PCIE的组织结构
  




