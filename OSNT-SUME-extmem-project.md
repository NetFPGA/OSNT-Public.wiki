This is a description for the [OSNT External-Memory based Generator](https://github.com/NetFPGA/OSNT-SUME-live/tree/master/projects/osnt-extmem)(OSNT-EXTMEM) project. 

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

The OSNT-EXTMEM project consists of a traffic generator and monitor part. There is no change in the traffic monitor.
The OSNT SUME traffic generator generates packets according to pre-loaded PCAP
traces. Currently, the system is designed based Xilinx embedded BRAM cores. The
maximum trace dimension allowed strictly depends on the size of BRAM resources
available on the FPGA. The system actually consists of four functional units:
The Arbiter selects packets and forwards them at their departure time. The
Delay Module (DM) and Rate Limiter (RL) control delay and rate for each flow.
Finally, the packet is passed to the 10GbE Inteface which transmits it onto the
wire.

The _TX timestamp module (TS)_ is being used only in the [OSNT SUME](OSNT SUME)
project (where also the RX Timestamp feature is enabled).
