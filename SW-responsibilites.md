Taken from Ben Widawsky \[1\]

# cxl_acpi

`./drivers/cxl/acpi.c`

- driver's probe() binds to the acpi device 'ACPI0017:00'
- calls cxl_port routines, eg. devm_cxl_add_port(), for port creation for platform device 'ACPI0017:00' and host bridges 'ACPI0016' found on acpi bus
- populates the decoder/interleaver at root0
- in case PCI is scanned before ACPI, re-trigger memdev attach

# cxl_pci

`drivers/cxl/pci.c`

Implements PCI exclusive functionality for a cxl device. In detail:
- probes like a typical PCI device `{ PCI_DEVICE_CLASS((PCI_CLASS_MEMORY_CXL << 8 | CXL_MEMORY_PROGIF), ~0)}`
- creates the memX device and registers on the CXL bus
  - cxl_mem can’t run until cxl_pci is done
- registers a CXL mailbox with cxl_core

# cxl_mem

`drivers/cxl/mem.c`

- mem device gets added by cxl_pci and this drivers binds to
- connects a device enumerated with cxl_pci to CXL.mem, namely devm_cxl_enumerate_ports() in which it scans for and adds all cxl_ports in this device's ancestry. Repeats until no more ports are added. Abort if a port add attempt fails
- cxl_mem driver adds the device it is bound to as a CXL endpoint-port for use in higher level operations

# cxl_core
# cxl_port

# Figures from Ben

[[pdfs/cxl_sw_responsibilites.png|align=center]]  
[[pdfs/sw_responsibilites_enumerate_time.png|align=center]] 