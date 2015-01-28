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
  * NetFPGA-10G Specific cores
    * [DMA](DMA-v2.00)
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


**TX TIMESTAMP FEATURE:** Enabling the TX TIMESTAMP feature can be done from the Generator CLI located in _~/OSNT/code/osnt_sw/apps/tools/osnt_generator/cli_ .
Once enabled, part of the packet data to be transmitted is being overwritten with the following information:
* **Static Signature:** 0xdeadbeef
* **Packet counter** (32 bit)
* **TX Timestamp** (64 bit)

The system inserts the information at the requested offset (The value provided in the TX Timestamp offset register is multiplied by 32 to select the exact location in the packets in terms of bit)

