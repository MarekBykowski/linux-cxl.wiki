## Intro

Heavily inspired from slides by Ben Widawsky \[1\].

CXL PoC is available in qemu, and linux kernel. There is also a tool automating building the CXL and running on qemu. Let us try it on. An excerpt from the slides \[1\]:

> - Communications
>   - #cxl on OFTC
>   - linux-cxl@vger.kernel.org
> - Drivers
>   - https://gitlab.shared.pub.tds.tieto.com/ARMCompDev/linux-cxl.git, branch: cxl_6
> - QEMU
>   - https://gitlab.com/bwidawsk/qemu
>   - https://gitlab.shared.pub.tds.tieto.com/ARMCompDev/run_qemu.git, branch cxl_6
> - Userspace
>   - https://github.com/pmem/ndctl/tree/cxl-2.0v3
>   - https://gitlab.com/bwidawsk-cxl/cxl_rs

**Note**, branches cxl_6 for linux-cxl and run_qemu are our modifcations to bring it all up and running.

## Demo

Go to linux-cxl and `make cxl_defconfig`. That builds Linux kernel config with the CXL enabled. Go then to run_qemu cloned and run `run_qemu_with_cxl.sh`. Once system gets booted invoke `cxl list -MH` [2]. You shoud see:
```
root@localhost:~# cxl list -M      
[                                  
  {                                
    "memdev":"mem0",               
    "pmem_size":268435456,         
    "ram_size":0                   
  },                               
  {                                
    "memdev":"mem1",               
    "pmem_size":268435456,         
    "ram_size":0                   
  }                                
]                                  
```

## Details

[[SW responsibilites]]  

## References

[1] [cxl slides](pdfs/LPC-CXL.pdf)  
[2] cxl is part of https://docs.pmem.io/ndctl-user-guide/  
[3] libnvdimm - kernel / libndctl - userspace helper library  