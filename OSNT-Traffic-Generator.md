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

The OSNT traffic generator generates packets and then analyses their statistics upon return, as illustrated in architecture diagram, below. It consists of several micro-engines (_as of now only PCAP engine is implemented_), each of which generates traffic according to a given traffic model, list of flow values and data patterns from which we generate packet size, rate and inter-packet delays.  The traffic generator consists of five functional units: The Arbiter selects packets and forwards them at their departure time. The Delay Module (DM) and Rate Limiter (RL) control delay and rate for each flow, before passing packets to the Timestamping (TS) module. Finally, the packet is passed to the (10GbE) MAC which transmits it onto the wire.

The traffic generator also receives incoming packets and produce port- and flow-level statistics. Received packets enter the system through a MAC, and are aggregated through a round-robin input arbiter, before arriving at the statistics collection module. This feature is not yet implemented and, currently, all incoming packets are relayed to the host software, where the statistics are calculated offline.

![](osnt-tg-arch.jpg)

## Implementation

In the project directory, run `make`:

    cd osnt/code/project/osnt_generator
    make

## Software

Please refer to the software documentation on using the OSNT traffic generator.

## Limitations and Future Work

   * The items marked in grey (i.e., micro-engines, statistics collector, and timestamp module) are currently work-in-prgroess. 
   * At present, PCAP engine has the maximum throughput of 24Gbps. Thus, line-rate is not guaranteed when sending traffic for more than two interfaces.

## Custom Implementation 
### "incase timing is not met"

Normally, if you do changes in the project, chances are that it won't meet the timing with current settings in the makefile. In that case, please follow the following steps to meet the timing:

First, make sure that you have compiled global libraries under the "lib" directory by running `make` under the root folder:  

    $ cd ~/osnt/code  
    $ make 

Then navigate to the "osnt_generator" project directory:
   
    $ cd ~/osnt/code/projects/osnt_generator/hw

Invoke `make` with `netlist` flag to generate gate-level netlist of the project:

    $ make netlist

Once gate-level netlist is generated, navigate to "ise" directory and invoke ISE tool:

    $ cd ~/osnt/code/projects/osnt_generator/hw/ise
    $ ise ise.xise

In ISE window, navigate to "Tools -> SmartXplorer" and select "Launch SmartXplorer", as shown in the figure below. 

![](ise-sx.png)

Select the desired configuration/iterations and start SmartXplorer. (Now sit back and relax, and wait for the SmartXplorer to finish.) 

Once finished, select the strategy with zero timing score and press "Copy Results". 

Press "Generate Programming File" in the "processes" pane to generate the bit file.

Close ISE, and navigate to the "sw/embedded" directory and run `make`. This will embed the bitfile with the microblaze code.

    $ cd ~/osnt/code/projects/osnt_generator/sw/embedded
    $ make

This will generate the final "download.bit" under the `~/osnt/code/projects/osnt_generator/sw/embedded/resutls` directory.