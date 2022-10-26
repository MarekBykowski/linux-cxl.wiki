# Intro

Heavily inspired from slides by Ben Widawsky \[1\].

CXL is available in qemu, and linux kernel. There is also a tool, run_qemu, automating building it all and running on qemu.

origin:
linux cxl: `https://git.kernel.org/pub/scm/linux/kernel/git/cxl/cxl.git`, tag: `cxl-for-6.0`  
qemu: `https://gitlab.com/bwidawsk/qemu.git`, branch: `master`  
run_qemu: https://github.com/pmem/run_qemu.git, branch: `master`  

my forks:
linux cxl: `git@gitlab.shared.pub.tds.tieto.com:ARMCompDev/linux-cxl.git`, branch: `cxl_6` based on tag `cxl-for-6.0` from origin, so not the latest
qemu: `git@gitlab.shared.pub.tds.tieto.com:ARMCompDev/qemu.git`, branch `master`, based on master from origin, so the latest
run_qemu: `git@gitlab.shared.pub.tds.tieto.com:ARMCompDev/run_qemu.git`, branch: `cxl_6`, based on main from origin, the latest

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

Upon booting Linux go to linux-cxl and `make cxl_defconfig`. That builds Linux kernel config with the CXL enabled. Go then to run_qemu cloned and run `run_qemu_with_cxl.sh`. Once system gets booted invoke `cxl list -MH` [2]. You shoud see:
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
- cxl_mem devices, mem3 and and mem4 implement `endpoint3` and... surprisingly not eeing `endpoint4`
  - endpoint3: uport is mem3, there is no dport, we reached the bottom
  - ...
- note also, for a reason it misses endpoints 1 and 2 that should uport to ACPI0016:01  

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

# Debugs

My lousy debugs in a go to understand what is going around is
```
root@localhost:~# dmesg |grep mb:
[    1.161213] mb: cxl_core_init() from do_one_initcall+0x3f/0x1e0()
[    1.161408] mb: cxl_acpi_probe() <- platform_probe(): pdev->name ACPI0017:00/dev->init_name  populated frm qemu
[    1.161419] mb: devm_cxl_add_port() <- cxl_acpi_probe(): host device ACPI0017:00: add cxl port device root0:  (root port)
[    1.161662] mb: cxl_acpi_probe() <- platform_probe(): devices on acpi's bus LNXSYSTM:00 LNXSYBUS:00 PNP0A08:00 device:00 PNP0303:00 PNP0F13:00 PNP0400:00 PNP0501:00 PNP0B00:00 device:01 PNP0A06:00 PNP0A06:01 PNP0A06:02 PNP0A06:03 QEMU
0002:00 device:02 device:03 device:04 device:05 device:06 PNP0C01:00 PNP0C0F:00 PNP0C0F:01 PNP0C0F:02 PNP0C0F:03 PNP0C0F:04 PNP0C0F:05 PNP0C0F:06 PNP0C0F:07 PNP0C0F:08 PNP0C0F:09 PNP0C0F:0a PNP0C0F:0b PNP0C0F:0c PNP0C0F:0d PNP0C0F:0e PNP
0C0F:0f PNP0103:00 ACPI0010:00 LNXCPU:00 LNXCPU:01 LNXCPU:02 LNXCPU:03 LNXCPU:04 LNXCPU:05 LNXCPU:06 LNXCPU:07 PNP0A06:04 PNP0C80:00 PNP0C80:01 PNP0C80:02 PNP0C80:03 ACPI0016:00 ACPI0016:01 ACPI0017:00 ACPI0012:00 device:07 device:08 dev
ice:09 device:0a LNXSYBUS:01 LNXPWRBN:00
[    1.161821] mb: add_host_bridge_dport() <- bus_for_each_dev(): ctx.chbcr b80400000
[    1.161829] mb: add_dport() <- add_host_bridge_dport(): add dport ACPI0016:00 to uport ACPI0017:00
[    1.161840] mb: add_host_bridge_dport() <- bus_for_each_dev(): ctx.chbcr b80410000
[    1.161847] mb: add_dport() <- add_host_bridge_dport(): add dport ACPI0016:01 to uport ACPI0017:00
[    1.161853] mb: res.name CXL mem res.start 0x0000000000000000 resource_size(res) 0
[    1.161855] mb: res.name CXL mem res.start 0x0000000000000000 resource_size(res) 0
[    1.161873] mb: devm_cxl_add_port() <- add_host_bridge_uport(): host device ACPI0017:00: add cxl port device port1:  to ACPI0016:00
[    1.161892] mb: devm_cxl_add_port() <- add_host_bridge_uport(): host device ACPI0017:00: add cxl port device port2:  to ACPI0016:01
[    1.165173] mb: add_dport() <- match_add_dports(): add dport 0000:bf:00.0 to uport ACPI0016:00
[    1.165765] mb: add_dport() <- match_add_dports(): add dport 0000:bf:01.0 to uport ACPI0016:00
[    1.187960] mb: devm_cxl_enumerate_decoders() <- cxl_port_probe(): success adding decoder to port port1
[    1.188336] mb: devm_cxl_add_port() <- devm_cxl_add_endpoint(): host device port1: add cxl port device endpoint3:  to 0000:bf:00.0
[    1.189403] mb: add_dport() <- match_add_dports(): add dport 0000:35:00.0 to uport ACPI0016:01
[    1.191175] mb: add_dport() <- match_add_dports(): add dport 0000:35:01.0 to uport ACPI0016:01
[    1.211895] mb: devm_cxl_enumerate_decoders() <- cxl_port_probe(): success adding decoder to port endpoint3
[    1.213836] mb: devm_cxl_enumerate_decoders() <- cxl_port_probe(): success adding decoder to port port2
```

# Details

[[SW responsibilites]]  

# References

[1] [cxl slides](pdfs/LPC-CXL.pdf)  
[2] cxl-cli is part of ndctl https://docs.pmem.io/ndctl-user-guide/  
[3] libnvdimm - kernel / libndctl - userspace helper library  
[4] Compute Express Link (CXL) Specification October 2020 Revision 2.0