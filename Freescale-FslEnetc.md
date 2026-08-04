This page covers the Real-time Ethernet Driver FslFec from NXP, formerly Freescale. The Real-time Ethernet Driver is built into the i.MX95 SoC families, among others.

The acontis internal name is **emllFslEnetc**

# Toradex Verdin iMX95
The MDIO bus is shared among all `fslenetc` instances, with Linux assigned as the MDIO master.

The required Device Tree changes can easily be applied via an overlay:

```dts
/dts-v1/;
/plugin/;
/ {
	fragment@0 {
		target-path = "/soc/pcie@4ca00000/ethernet@0,0";
		__overlay__ {
			compatible = "atemsys";
			atemsys-Ident = "FslEnetc";
			atemsys-Instance = <0x01>;
		};
	};
};
```