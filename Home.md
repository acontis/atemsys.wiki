# Device tree customization
This wiki contains adaptations to Linux device trees for different Real-time Ethernet Driver in order to be able to operate them with the EC-Master under Linux.

The collection will be expanded over time and can also serve as an example for adaptations to custom board device tree's.

- [[Broadcom Genet]]
- [[Cadence GEM/MACB]]
- [[Freescale FslEnetc]]
- [[Freescale FslFec]]
- [[Synopsys DesignWare 3504]]
- [[Synopsys DesignWare Cores XGMAC]]
- [[Texas Instruments CPSW]]
- [[Texas Instruments CPSWG]]
- [[Texas Instruments ICSS]]

# Kernel Modul Parameters

**AllowedPciDevices**

Select PCI / PCIe devices to be registered by atemsys. By default all PCI network devices are registered. Passing an empty string turns off the PCI driver registration. A semicolon separated list of devices defined by the following format can be passed:
```
<domain>:<bus>:<device>.<func>
```

Example: 
```
insmod atemsys AllowedPciDevices="0000:01:00.0;0000:02:00.0"
```

**loglevel**

Set atemsys log level (Default `KERN_INFO(6)`) according kernel log level definition.

Example: 
```
insmod atemsys loglevel=3
```

# Error Handling
## HAVE_ACCESS_OK_TYPE
On non-mainstream kernels the parameters of the kernel function `access_ok()` may differ.

Then add
```
CFLAGS_MODULE=-DHAVE_ACCESS_OK_TYPE=1
```
or
```
CFLAGS_MODULE=-DHAVE_ACCESS_OK_TYPE=0
```
to the makefile

<pre>
modules:
	$(MAKE) -C $(KERNELDIR) M=$(shell pwd) <em>CFLAGS_MODULE=-DHAVE_ACCESS_OK_TYPE=1</em> modules
</pre>