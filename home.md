## Intro

Heavily inspired from slides by Ben Widawsky \[1\].

CXL is available in qemu, and linux kernel. There is also a tool automating building it all and running on qemu run_qemu.

cxl linux kernel: `git@gitlab.shared.pub.tds.tieto.com:ARMCompDev/linux-cxl.git`, branch `cxl_6`  
qemu: `git@gitlab.shared.pub.tds.tieto.com:ARMCompDev/qemu.git`, branch `master`  
run_qemu: `git@gitlab.shared.pub.tds.tieto.com:ARMCompDev/run_qemu.git`, branch: `cxl_6`

**Note**, branches `cxl_6` for cxl linux kernel and run_qemu are our modifcations to bring it all up and running. To date we haven't made any changes to qemu, so that you should stay on master branch.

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

## Details

[[SW responsibilites]]  

## References

[1] [cxl slides](pdfs/LPC-CXL.pdf)  
[2] cxl is part of https://docs.pmem.io/ndctl-user-guide/  
[3] libnvdimm - kernel / libndctl - userspace helper library  