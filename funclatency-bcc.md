* how to know the func name
   > nm /mnt/ceph/buidl/bin/ceph-osd|grep _flush_range
     >> 0000000000bbdb30 T _ZN6BlueFS12_flush_rangeEPNS_10FileWriterEmm 
* trace one func
 > funclatency -p `pidof ceph-osd` -d 60 '/mnt/ceph/build/bin/ceph-osd:_ZN6BlueFS12_flush_rangeEPNS_10FileWriterEmm'
* trace all func of BlueFS(-F:show a separate histogram per function)
> funclatency -p `pidof ceph-osd` -d 60 -F '/mnt/ceph/build/bin/ceph-osd:_ZN6BlueFS12*'
* trace two different func of different class((-F:show a separate histogram per function))
> funclatency -p `pidof ceph-osd` -d 60 -F '/mnt/ceph/build/bin/ceph-osd:_ZN6BlueFS12*|\*aio_write\*'

     




