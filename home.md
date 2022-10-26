# Intro

Heavily inspired from slides by Ben Widawsky \[1\].

CXL is available in qemu, and linux kernel. There is also a tool, run_qemu, automating building it all and running on qemu.

cxl linux kernel: `git@gitlab.shared.pub.tds.tieto.com:ARMCompDev/linux-cxl.git`, branch `cxl_6`  
qemu: `git@gitlab.shared.pub.tds.tieto.com:ARMCompDev/qemu.git`, branch `master`  
run_qemu: `git@gitlab.shared.pub.tds.tieto.com:ARMCompDev/run_qemu.git`, branch: `cxl_6`

Note, branches `cxl_6` for cxl linux kernel and run_qemu are our modifcations to bring it all up and running. To date we haven't made any changes to qemu, so that you should stay on master branch.

# Demo

## Linux config

First we have to enable the CXL support in Linux:

```
bykowmar@ubuntu:~/repos/cxl$ grep -i cxl .config
CONFIG_CXL_BUS=y
CONFIG_CXL_PCI=y
CONFIG_CXL_MEM_RAW_COMMANDS=y
CONFIG_CXL_ACPI=y
CONFIG_CXL_MEM=y
CONFIG_CXL_PORT=y
CONFIG_CXL_SUSPEND=y
CONFIG_CXL_REGION=y
```

## Demo running

Upon bootking Linux go to linux-cxl and `make cxl_defconfig`. That builds Linux kernel config with the CXL enabled. Go then to run_qemu cloned and run `run_qemu_with_cxl.sh`. Once system gets booted invoke `cxl list -MH` [2]. You shoud see:
```
root@localhost:~# cxl list -M        
[                                    
  {                                  
    "memdev":"mem0",                 
    "pmem_size":268435456,           
    "ram_size":0                     
  },                                 
  {                                  
    "memdev":"mem2",                 
    "pmem_size":268435456,           
    "ram_size":0                     
  },                                 
  {                                  
    "memdev":"mem1",                 
    "pmem_size":268435456,           
    "ram_size":0                     
  },                                 
  {                                  
    "memdev":"mem3",                 
    "pmem_size":268435456,           
    "ram_size":0                     
  }                                  
]                                                                     
```

# CXL bus: Theory of operation

## Sample decode topology (excerpt from [4]). What is it all about?

The purpose of it is to have a HDM (Host-Device-Memory) decoders set that allows the consecutive memory of the Host to be mapped to different CXL devices at a uniform interval. To illustrate it see the Figure below. The topology is to decode the HPA (Host-Processor-Address) range from 16 thr 20TB. It comprises of 2x switches and 4x memory devices behind each CXL switch (=8x devices all together). The root complex splits the range into half, each switch splits each half into 4. To each device it apears so as the range is 8 ways interleaved at 1K. For instance the leftmost CXL Device receives 1KB ranges starting with HPAs 16TB, 16TB+8KB, 16TB+16KB, …, 20TB-8KB. **Note though it is illustration purposes and not the topology the qemu emulates!**

[[pdfs/hdm1.png|align=center]]

## Topology emulated in qemu

The topology emulated in qemu is as follows:

[[pdfs/qemu_cxl_topology.png|align-center]]

```
root@localhost:~# lspci -tv                                          
-+-[0000:bf]-+-00.0-[c0]----00.0  Intel Corporation Device 0d93      
 |           \-01.0-[c1]----00.0  Intel Corporation Device 0d93      
 +-[0000:35]-+-00.0-[36]----00.0  Intel Corporation Device 0d93      
 |           \-01.0-[37]----00.0  Intel Corporation Device 0d93      
```

## CXL port topology

The decode structure is a descendent of the cxl port, so that let's start off it.

struct cxl_port is a logical collection of one `uport` and one or more `dports`. `uport` are devices that implement the decoder, whereas `dports` are are the devices the decoder decodes the address ranges to.

CXL DVSEC pointing to component registers with the HDM decoder capability.

As-per cxl port topology listed out down the read the roles of the devices are:  
- platform firmware device, CXL Early Discovery Table (CEDT) ACPI0017, implements a cxl_port device (in short port) `root0`
  - `root0`: uport is ACPI0017, dports are ACPI0016:00 and ACPI0016:01
- CXL Host Bridge, ACPI0016, two instances, ACPI0016:00, and ACPI0016:01, implement `port1` and `port2` respectively
  - port1: uport is ACPI0016:00, dports are 0000:bf:00.0 and 0000:bf:01.0 respectively
  - port2: uport is ACPI0016:01, dports are 0000:35:00.0 and 0000:35:01.0 respectively
- cxl_mem devices, mem3 and and mem4 implement `endpoint3` and and `endpoint4`
  - endpoint3: uport is mem3, there is no dport, we reached the bottom
  - endpoint4: uport is mem1, -//-
- _note_, for a reason it misses endpoints 1 and 2 that should uport to ACPI0016:01  

Once we have the ports registered we can enumerate the decoders for the ports. How Linux does it around qemu is shown below:
```
root@localhost:~# dmesg|grep devm_cxl_enumerate_decoders
[    1.187960] mb: devm_cxl_enumerate_decoders() <- cxl_port_probe(): success adding decoder to port port1
[    1.211895] mb: devm_cxl_enumerate_decoders() <- cxl_port_probe(): success adding decoder to port endpoint3
[    1.213836] mb: devm_cxl_enumerate_decoders() <- cxl_port_probe(): success adding decoder to port port2
```

```
root@localhost:~# tree /sys/bus/cxl/devices/root0                                                    
/sys/bus/cxl/devices/root0                                                                           
├── devtype                                                                                          
├── dport191 -> ../../../LNXSYSTM:00/LNXSYBUS:00/ACPI0016:00                                         
├── dport53 -> ../../../LNXSYSTM:00/LNXSYBUS:00/ACPI0016:01                                          
├── modalias                                                                                         
├── port1                                                                                            
│   ├── decoder1.0                                                                                   
│   │   ├── devtype                                                                                  
│   │   ├── interleave_granularity                                                                   
│   │   ├── interleave_ways                                                                          
│   │   ├── locked                                                                                   
│   │   ├── modalias                                                                                 
│   │   ├── region                                                                                   
│   │   ├── size                                                                                     
│   │   ├── start                                                                                    
│   │   ├── subsystem -> ../../../../../../bus/cxl                                                   
│   │   ├── target_list                                                                              
│   │   ├── target_type                                                                              
│   │   └── uevent                                                                                   
│   ├── devtype                                                                                      
│   ├── dport0 -> ../../../../pci0000:bf/0000:bf:00.0                                                
│   ├── dport1 -> ../../../../pci0000:bf/0000:bf:01.0                                                
│   ├── driver -> ../../../../../bus/cxl/drivers/cxl_port                                            
│   ├── endpoint3                                                                                    
│   │   ├── decoder3.0                                                                               
│   │   │   ├── devtype                                                                              
│   │   │   ├── dpa_resource                                                                         
│   │   │   ├── dpa_size                                                                             
│   │   │   ├── interleave_granularity                                                               
│   │   │   ├── interleave_ways                                                                      
│   │   │   ├── locked                                                                               
│   │   │   ├── modalias                                                                             
│   │   │   ├── mode                                                                                 
│   │   │   ├── region                                                                               
│   │   │   ├── size                                                                                 
│   │   │   ├── start                                                                                
│   │   │   ├── subsystem -> ../../../../../../../bus/cxl                                            
│   │   │   ├── target_type                                                                          
│   │   │   └── uevent                                                                               
│   │   ├── devtype                                                                                  
│   │   ├── driver -> ../../../../../../bus/cxl/drivers/cxl_port                                     
│   │   ├── modalias                                                                                 
│   │   ├── subsystem -> ../../../../../../bus/cxl                                                   
│   │   ├── uevent                                                                                   
│   │   └── uport -> ../../../../../pci0000:bf/0000:bf:01.0/0000:c1:00.0/mem0                        
│   ├── endpoint4                                                                                    
│   │   ├── decoder4.0                                                                               
│   │   │   ├── devtype                                                                              
│   │   │   ├── dpa_resource                                                                         
│   │   │   ├── dpa_size                                                                             
│   │   │   ├── interleave_granularity                                                               
│   │   │   ├── interleave_ways                                                                      
│   │   │   ├── locked                                                                               
│   │   │   ├── modalias                                                                             
│   │   │   ├── mode                                                                                 
│   │   │   ├── region                                                                               
│   │   │   ├── size                                                                                 
│   │   │   ├── start                                                                                
│   │   │   ├── subsystem -> ../../../../../../../bus/cxl                                            
│   │   │   ├── target_type                                                                          
│   │   │   └── uevent                                                                               
│   │   ├── devtype                                                                                  
│   │   ├── driver -> ../../../../../../bus/cxl/drivers/cxl_port                                     
│   │   ├── modalias                                                                                 
│   │   ├── subsystem -> ../../../../../../bus/cxl                                                   
│   │   ├── uevent                                                                                   
│   │   └── uport -> ../../../../../pci0000:bf/0000:bf:00.0/0000:c0:00.0/mem1                        
│   ├── modalias                                                                                     
│   ├── subsystem -> ../../../../../bus/cxl                                                          
│   ├── uevent                                                                                       
│   └── uport -> ../../../../LNXSYSTM:00/LNXSYBUS:00/ACPI0016:00                                     
├── port2                                                                                            
│   ├── decoder2.0                                                                                   
│   │   ├── devtype                                                                                  
│   │   ├── interleave_granularity                                                                   
│   │   ├── interleave_ways                                                                          
│   │   ├── locked                                                                                   
│   │   ├── modalias                                                                                 
│   │   ├── region                                                                                   
│   │   ├── size                                                                                     
│   │   ├── start                                                                                    
│   │   ├── subsystem -> ../../../../../../bus/cxl                                                   
│   │   ├── target_list                                                                              
│   │   ├── target_type                                                                              
│   │   └── uevent                                                                                   
│   ├── devtype                                                                                      
│   ├── dport0 -> ../../../../pci0000:35/0000:35:00.0                                                
│   ├── dport1 -> ../../../../pci0000:35/0000:35:01.0                                                
│   ├── driver -> ../../../../../bus/cxl/drivers/cxl_port                                            
│   ├── modalias                                                                                     
│   ├── subsystem -> ../../../../../bus/cxl                                                          
│   ├── uevent                                                                                       
│   └── uport -> ../../../../LNXSYSTM:00/LNXSYBUS:00/ACPI0016:01                                     
├── subsystem -> ../../../../bus/cxl                                                                 
├── uevent                                                                                           
└── uport -> ../../ACPI0017:00 
```

## Details

[[SW responsibilites]]  

## References

[1] [cxl slides](pdfs/LPC-CXL.pdf)  
[2] cxl-cli is part of ndctl https://docs.pmem.io/ndctl-user-guide/  
[3] libnvdimm - kernel / libndctl - userspace helper library  
[4] Compute Express Link (CXL) Specification October 2020 Revision 2.0