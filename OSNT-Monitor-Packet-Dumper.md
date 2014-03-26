## Name

OSNT Monitor Packet Dumper

## Version

v1.00a

## Author

Yilong Geng (gengyl08_at_stanford.edu)

## Type

APP (SW)

## Location

osnt_sw/apps/monitor.c

## Description

This piece of code is used to cooperate with the osnt_driver and dump received packets into pcapng/pcap files. This app reads from the ring buffer, updates the buffer header addresses and write the packets into pcap files.