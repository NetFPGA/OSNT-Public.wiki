This is a description for the [OSNT External-Memory based
Generator](https://github.com/NetFPGA/OSNT-SUME-live/tree/master/projects/osnt-extmem)(OSNT-EXTMEM)
project exploiting the external memories for the pcap replay engine to load a
large size of traces. The OSNT-EXTMEM project consists of a traffic generator
and monitor part. There is no change in the traffic monitor.

## IP Cores

  * OSNT SUME IP cores
    * [External-Memory-Based PCAP Replay Engine](https://github.com/NetFPGA/OSNT-SUME-live/tree/master/lib/hw/osnt/cores/osnt_sume_extmem_pcap_replay_engine_v1_00)
    * [QDR-A Memory Controller](https://github.com/NetFPGA/OSNT-SUME-live/tree/master/lib/hw/osnt/cores/osnt_sume_qdrA_v1_00)
    * [QDR-C Memory Controller](https://github.com/NetFPGA/OSNT-SUME-live/tree/master/lib/hw/osnt/cores/osnt_sume_qdrC_v1_00)
    * [DDR3-A Memory Controller](https://github.com/NetFPGA/OSNT-SUME-live/tree/master/lib/hw/osnt/cores/osnt_sume_ddr3A_v1_00)
    * [DDR3-B Memory Controller](https://github.com/NetFPGA/OSNT-SUME-live/tree/master/lib/hw/osnt/cores/osnt_sume_ddr3B_v1_00)
    * Inter Packet Delay
    * Rate Limiter
    * Extract Metadata
    * 10G TX Interfaces
  * NetFPGA-SUME cores
    * RIFFA DMA
    * Input Arbiter
    * NIC Output Port Lookup
  * Xilinx and Microblaze Subsystem
    * Xilinx AXI Peripheral
    * [axi_interconnect](http://www.xilinx.com/support/documentation/ip_documentation/ds768_axi_interconnect.pdf)
    * [MicroBlaze](http://www.xilinx.com/tools/microblaze.htm)
    * [lmb_v10](http://www.xilinx.com/support/documentation/ip_documentation/lmb_v10.pdf)
    * [lmb_bram_if_cntlr](http://www.xilinx.com/support/documentation/ip_documentation/lmb_bram_if_cntlr.pdf)
    * [bram_block](http://www.xilinx.com/support/documentation/ip_documentation/bram_block.pdf)
    * [proc_sys_reset](http://www.xilinx.com/support/documentation/ip_documentation/proc_sys_reset.pdf)
    * [clock_generator](http://www.xilinx.com/support/documentation/ip_documentation/clock_generator.pdf)

## Description

<p align="center">
<img src="extmem-generator.png" width="80%" height="80%" > 
</p>

To build the bit file for the OSNT-EXTMEM project, go to [the project
directory](https://github.com/NetFPGA/OSNT-SUME-live/tree/master/projects/osnt-extmem)
and then run "make". If it is succeeded, the bit file, osnt-extmem.bit, can be
found in [the bitfile
directory](https://github.com/NetFPGA/OSNT-SUME-live/tree/master/projects/osnt-extmem),
which is created after completion of the build. Make sure every steps done in
the [OSNT SUME getting Started
Guide](https://github.com/NetFPGA/OSNT-Public/wiki/OSNT-SUME-Getting-Started-Guide).

The figure shows the traffic generator implemented with the external memory
controllers for QDR and DDR3 memories.  The size of each QDR is 75Mbits so that
it can store a pcap file of about 9Mbytes. The size of DDR3 memories is
4Gbytes.  The QDR A and C memories are mapped to the nf0 and nf1 interfaces,
respectively. The DDR3 A and B memories are mapped to the nf2 and nf3
interfaces, respectively, as well. Therefore, if a user want to load a large
size of pcap files for the traffic generation, the nf2 and nf3 interfaces are
suitable. The way of loading the pcap file is the same with the previous way
using [GUI](https://github.com/NetFPGA/OSNT-Public/wiki/OSNT-SUME-applications) and [CLI](https://github.com/NetFPGA/OSNT-Public/wiki/OSNT-SUME-CLI). However, we recommend to use the CLI if a large pcap
needs to be loaded.

Below is some information how long it takes to load the pcap file into the QDR and DDR3 memories.

* DDR3
    * 1Gbytes ~28Min.
    * 100Mbytes ~3Min.
    * 10Mbytes ~21Sec.
    * 1Mbytes ~6Sec.

* QDR 
    * 1Mbytes ~6Sec.


