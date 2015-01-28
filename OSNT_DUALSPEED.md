## Location﻿

osnt/code/projects/osnt_dualspeed

## IP Cores

  * OSNT Specific cores
    * [10G MAC Interface v1.20](10G-MAC-Interface-v1.20)
    * [1G MAC Interface v1.20](1G-MAC-Interface-v1.20)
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
This project is a variation of OSNT project in terms of port speed.
Port 0 (the one nearest to the PCI-e) and Port 1 are set as 1G interfaces, while the others as 10G ones.

## Setup of the Project
Once you download the bitfile located in _osnt/code/projects/osnt_dualspeed/bitfiles/_ you need also to program the interfaces correctly.
To do so, please use the application **ael2005_conf** located in _osnt/code/osnt_sw/apps/utilities/interface_init_ and follow the instructions to set Port0 and Port1 in 1G mode, while Port2 and Port3 in 10G mode.

## Enabling the TX Timestamp Feauture:
Enabling the TX TIMESTAMP feature can be done from the Generator CLI located in _~/OSNT/code/osnt_sw/apps/tools/osnt_generator/cli_dualspeed_ .
Once enabled, part of the packet data to be transmitted is being overwritten with the following information:
* **Static Signature:** 0xdeadbeef
* **Packet counter** (32 bit)
* **TX Timestamp** (64 bit)

The system inserts the information at the requested offset (The value provided in the TX Timestamp offset register is multiplied by 32 to select the exact location in the packets in terms of bit)


## Important information
The actual generation GUI (located in _osnt/code/osnt_sw/apps/osnt_gui_) can be used also for this project.
Please, remember to **ENABLE** the rate limiter for **port0** and **port1** since they are 1G and not 10G as in the standard OSNT project).





