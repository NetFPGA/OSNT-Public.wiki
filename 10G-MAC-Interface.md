## Name

osnt_10g_interface

## Version

v1.11a

## Author

Gianni Antichi (gianni.antichi_at_cl.cam.ac.uk)

## Type

pcore (HW)

## Location

lib/hw/osnt/pcores/nf10_10g_interface_v1_11_a/

## Interface Types

XAUI
AXI4-Stream

## Busses

M_AXIS: Master AXI4-Stream (RX) bus, 64bit

S_AXIS: Slave AXI4-Stream (TX) bus, 64bit

M_AXIS_ERR: Master AXI4-Stream (ERR) bus, 0bit, [handshake only](https://github.com/NetFPGA/NetFPGA-public/wiki/Standard-IP-Interfaces)


## Parameters

C_XAUI_REVERSE: Must be 1 for Port 0, 1, 2; 0 for Port 3. Please consult the schematic for more information

C_XAUI_CONFIGURATION: XAUI configuration vector. See Xilinx XAUI core documentation for more information.

C_XGMAC_CONFIGURATION: 10G Ethernet MAC configuration vector. See Xilinx 10G Ethernet MAC core documentation for more information.

C_M_AXIS_DATA_WIDTH: Data width of the master AXI4-Stream (RX) bus. Must be 64

C_S_AXIS_DATA_WIDTH: Data width of the slave AXI4-Stream (TX) bus. Must be 64

TIMESTAMP_WIDTH: width of the stamp counter

## Register map

No registers are implemented for v1.11a.

## Description

This pcore is a combination of Xilinx [XAUI](http://www.xilinx.com/products/ipcenter/XAUI.htm) and [10G MAC](http://www.xilinx.com/products/ipcenter/DO-DI-10GEMAC.htm) IP cores, in addition to an AXI4-Stream adapter. Incoming XAUI signals from AEL2005 are firstly transformed into XGMII signals by Xilinx XAUI core. The XGMII signals are read in by Xilinx 10G MAC and finally transformed into AXI4-Stream. The TX side follows the exact same path but in the opposite direction.

There is one additional AXI4-Stream bus for transmitting bad_frame signal provided by Xilinx 10G MAC. For more information about NetFPGA Standard IP Interfaces, please see [here](https://github.com/NetFPGA/NetFPGA-public/wiki/Standard-IP-Interfaces).

Packets are timestamped as close to the physical Ethernet device as possible so as to minimize FIFO-generated jitter and permit accurate latency measurement.
