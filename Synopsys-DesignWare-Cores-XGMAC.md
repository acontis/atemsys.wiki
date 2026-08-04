This page covers the Real-time Ethernet Driver DesignWare Cores XGMAC from Synopsys. The Real-time Ethernet Driver is built into several SoC's as IP core.

The acontis internal name is **emllDwXgmac**

# NVIDIA Jetson Orin AGX
To run the `emllDwXgmac` Real-time Ethernet Driver with the parameter `EC_T_LINK_PARMS_DWXGMAC::ePhyInterface = ePHY_OSDRIVER` the interrupts in the `mdio/phy@0` node must be disabled.

<pre><code>
ethernet@6800000 {<strong>
	compatible = "atemsys";
	atemsys-Ident = "DwXgmac";
	atemsys-Instance = <0x1>;</strong>
	...
	mdio {
		compatible = "nvidia,eqos-mdio";
		...
		phy@0 {
			compatible = "ethernet-phy-ieee802.3-c45";<strong>
			#interrupt-parent = <0xf5>;
			#interrupts = <0x93 0x08>;</strong>
		};
	};
};
</code></pre>

# NVIDIA Jetson Thor AGX
The NVIDIA Jetson AGX Thor features 4 interfaces. The `atemsys-Instance` map directly to the `ethernet@` interfaces:
- `ethernet@a808a10000` $\rightarrow$ `0x1`
- `ethernet@a808b10000` $\rightarrow$ `0x2`

<pre><code>
ethernet@a808a10000 {<strong>
	compatible = "atemsys";
	atemsys-Ident = "DwXgmac";
	atemsys-Instance = <0x1>;</strong>
	...
};
</code></pre>
