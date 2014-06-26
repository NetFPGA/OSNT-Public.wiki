## Location﻿

osnt/code/projects/osnt_generator

## IP Cores

  * OSNT Specific cores
    * [PCAP Replay Engine](Pcap-Replay)
    * [Inter Packet Delay](Inter-Packet-Delay)
    * [Rate Limiter](Rate-Limiter)
    * [Extract Metadata](Extract-Metadata)
    * [DMA](OSNT-DMA)
  * NetFPGA-10G Specific cores
    * [10G MAC Interface](https://github.com/NetFPGA/NetFPGA-public/wiki/10G-MAC-Interface)
    * [MDIO Engine](https://github.com/NetFPGA/NetFPGA-public/wiki/MDIO-Engine)
    * [Input Arbiter](https://github.com/NetFPGA/NetFPGA-public/wiki/Input-Arbiter)
    * [NIC Output Port Lookup](https://github.com/NetFPGA/NetFPGA-public/wiki/NIC%20Output%20Port%20Lookup)
  * Xilinx AXI Peripheral
    * [axi_interconnect](http://www.xilinx.com/support/documentation/ip_documentation/ds768_axi_interconnect.pdf)
  * Microblaze Subsystem
    * [MicroBlaze](http://www.xilinx.com/tools/microblaze.htm)
    * [lmb_v10](http://www.xilinx.com/support/documentation/ip_documentation/lmb_v10.pdf)
    * [lmb_bram_if_cntlr](http://www.xilinx.com/support/documentation/ip_documentation/lmb_bram_if_cntlr.pdf)
    * [bram_block](http://www.xilinx.com/support/documentation/ip_documentation/bram_block.pdf)
    * [proc_sys_reset](http://www.xilinx.com/support/documentation/ip_documentation/proc_sys_reset.pdf)
    * [clock_generator](http://www.xilinx.com/support/documentation/ip_documentation/clock_generator.pdf)

## Description

![](osnt-tg-arch.jpg)

The OSNT traffic generator generates packets and then analyses their statistics upon return, as illustrated in architecture diagram, below. It consists of several micro-engines (_as of now only PCAP engine is implemented_), each of which generates traffic according to a given traffic model, list of flow values and data patterns from which we generate packet size, rate and inter-packet delays.  The traffic generator consists of five functional units: The Arbiter selects packets and forwards them at their departure time. The Delay Module (DM) and Rate Limiter (RL) control delay and rate for each flow, before passing packets to the Timestamping (TS) module. Finally, the packet is passed to the (10GbE) MAC which transmits it onto the wire.

The traffic generator also receives incoming packets and produce port- and flow-level statistics. Received packets enter the system through a MAC, and are aggregated through a round-robin input arbiter, before arriving at the statistics collection module. This feature is not yet implemented and, currently, all incoming packets are relayed to the host software, where the statistics are calculated offline.



