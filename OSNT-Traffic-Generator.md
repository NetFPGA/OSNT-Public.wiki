## Location﻿

osnt/code/projects/osnt_generator

## IP Cores

  * OSNT Specific cores
    * [PCAP Replay Engine](Pcap-Replay)
    * [Inter Packet Delay](Inter-Packet-Delay)
    * [Rate Limiter](Rate-Limiter)
    * [Extract Metadata](Extract-Metadata)
  * NetFPGA-10G Specific cores
    * [DMA](DMA-v2.00)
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

The OSNT traffic generator generates packets according to pre-loaded PCAP traces. Currently, the system allows to select only one trace per port and where required reproduce it in a continuous loop. The maximum trace dimension allowed strictly depends on the SRAM resources available on board. The system actually consists of four functional units: The Arbiter selects packets and forwards them at their departure time. The Delay Module (DM) and Rate Limiter (RL) control delay and rate for each flow. Finally, the packet is passed to the (10GbE) MAC which transmits it onto the wire.

The _TX timestamp module (TS)_ is being used only in the [OSNT](OSNT) project (where also the RX Timestamp feature is enabled).

### Future work

We are planning to implement several micro-engines, each of which generates traffic according to a given traffic model, list of flow values and data patterns from which we generate packet size, rate and inter-packet delays. In addition, we are planning to provide a Statistic Collector module for the received traffic.





