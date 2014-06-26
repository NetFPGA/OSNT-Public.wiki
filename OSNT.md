## Location﻿

osnt/code/projects/osnt

## IP Cores

  * OSNT Specific cores
    * [10G MAC Interface v1.20](10G-MAC-Interface-v1.20)
    * [Monitoring Output Port Lookup](Monitoring-Output-Port-Lookup)
    * [Packet Cutter](Packet-Cutter)
    * [Stamp Counter](Stamp-Counter)
    * [PCAP Replay Engine](Pcap-Replay)
    * [Inter Packet Delay](Inter-Packet-Delay)
    * [Rate Limiter](Rate-Limiter)
    * [Extract Metadata](Extract-Metadata)
    * [DMA](OSNT-DMA)
  * NetFPGA-10G Specific cores
    * [MDIO Engine](https://github.com/NetFPGA/NetFPGA-public/wiki/MDIO-Engine)
    * [Input Arbiter](https://github.com/NetFPGA/NetFPGA-public/wiki/Input-Arbiter)
    * [BRAM Output Queues](https://github.com/NetFPGA/NetFPGA-10G-live/wiki/BRAM-Output-Queues)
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

This is the combination of the [OSNT Traffic Generator](OSNT Traffic Generator) and [OSNT Traffic Monitor](OSNT Traffic Monitor) features into single FPGA device and single card. Using high-precision timestamping of departing and arriving packets, we can perform full line-rate, per-flow characterization of a network (device) under test.
**The software provided within the aforementioned projects can be also used for this one.**

