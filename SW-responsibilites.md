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
- Probed like a typical PCI device `{ PCI_DEVICE_CLASS((PCI_CLASS_MEMORY_CXL << 8 | CXL_MEMORY_PROGIF), ~0)}`
- create the memX device and register on the CXL bus
- Registers a CXL mailbox with cxl_core

# Figures from Ben

[[pdfs/cxl_sw_responsibilites.png|align=center]]  
[[pdfs/sw_responsibilites_enumerate_time.png|align=center]] 