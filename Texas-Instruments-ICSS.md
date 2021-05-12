This page covers the link layer ICSS from TI. The link layer is built into the AM335x, AM437x and AM57xx SoC families, among others.

The acontis internal name for this link layer is **emllICSS**

# AM57xx
In the following SDK sub-directory you find all device tree source files `.dts` and compiled versions `.dtb`:
```
/board-support/linux-rt-4.9.59+gitAUTOINC+273202a0d3-g273202a0d3/arch/arm/boot/dts
```
## Disabling PRU drivers
`am572x-pru-uio.dtsi`
<pre><code>
uio_pruss2_evt2: uio_pruss2_evt2 {
    compatible = "ti,uio-module-drv";
    interrupts = &lt;GIC_SPI 198 IRQ_TYPE_LEVEL_HIGH>;
    interrupt-mode = <1>;
    status = <strong>"disabled";</strong> //status = "okay";
};
            
uio_pruss2_evt3: uio_pruss2_evt3 {
    compatible = "ti,uio-module-drv";
    interrupts = &lt;GIC_SPI 199 IRQ_TYPE_LEVEL_HIGH>
    interrupt-mode = <1>;
    status = <strong>"disabled";</strong> //status = "okay";
};
</code></pre>
Add to the end:
<pre><code>
// acontis changes
            
&pruss_soc_bus1 {
    status = "disabled";
};
            
&pruss2_eth {
    compatible = "acontis,device";
    status="disabled";
    interrupt-parent = &lt;&crossbar_mpu>;
    interrupts = &lt;GIC_SPI 188 IRQ_TYPE_LEVEL_HIGH>,
                 &lt;GIC_SPI 189 IRQ_TYPE_LEVEL_HIGH>,
                 &lt;GIC_SPI 198 IRQ_TYPE_LEVEL_HIGH>,
                 &lt;GIC_SPI 199 IRQ_TYPE_LEVEL_HIGH>;
};
</code></pre>
:exclamation: If the TTS Feature isn't used, skip disabling the interrupts in the `UIO` and all `interrupt` properties below.
Keep only `status=disabled` for the `&pruss_soc_bus1` and `&pruss2_eth` nodes for the sake of simplicity. These `interrupt` properties instruct Linux to forward TTS interrupts from PRUSS via `CrossbarIRQ` controller to `GIC`.

### AM571x
There are two additional ETH sections on the AM571x, therefore `&pruss1_eth` must also be deactivated.

## Additional changes for TTS
PRU ICSS Link Layer can optionally use Time-Triggered Send feature.
<pre><code>
uio_pruss2_evt0: uio_pruss2_evt0 {
    compatible = "ti,uio-module-drv";
    interrupts = &lt;GIC_SPI 196 IRQ_TYPE_LEVEL_HIGH>;
    interrupt-mode = <1>;
    status = <strong>"disabled"</strong>; // status = "okay";
};
uio_pruss2_evt1: uio_pruss2_evt1 {
    compatible = "ti,uio-module-drv";
    interrupts = &lt;GIC_SPI 197 IRQ_TYPE_LEVEL_HIGH>;
    interrupt-mode = <1>;
    status = <strong>"disabled"</strong>; // status = "okay";
};
</code></pre>
### AM571x
Additional interrupts required
<pre><code>
&pruss2_eth {
    interrupts = &lt;GIC_SPI 188 IRQ_TYPE_LEVEL_HIGH>, 
                 &lt;GIC_SPI 189 IRQ_TYPE_LEVEL_HIGH>, 
                 &lt;GIC_SPI 198 IRQ_TYPE_LEVEL_HIGH>, 
                 &lt;GIC_SPI 199 IRQ_TYPE_LEVEL_HIGH>,
                 <strong>&lt;GIC_SPI 186 IRQ_TYPE_LEVEL_HIGH>,</strong>
                 <strong>&lt;GIC_SPI 187 IRQ_TYPE_LEVEL_HIGH>,</strong>
                 <strong>&lt;GIC_SPI 196 IRQ_TYPE_LEVEL_HIGH>,</strong>
                 <strong>&lt;GIC_SPI 197 IRQ_TYPE_LEVEL_HIGH>;</strong>
    <strong>interrupt-names = "tx_1", "tx_2", "tx_3", "tx_4", "rx_1", "rx_2", "rx_3", "rx_4";</strong>
};
</code></pre>
## Atemsys as Device Tree Ethernet Driver
Expand the `&pruss2_eth` node
<pre><code>
&pruss2_eth {
    <strong>compatible = "atemsys", "acontis,device";
    atemsys-Ident = "ICSS";
    status = "okay";</strong>
    interrupt-parent = &lt;&crossbar_mpu>;
    interrupts = &lt;GIC_SPI 188 IRQ_TYPE_LEVEL_HIGH>,
                &lt;GIC_SPI 189 IRQ_TYPE_LEVEL_HIGH>,
                &lt;GIC_SPI 198 IRQ_TYPE_LEVEL_HIGH>,
                &lt;GIC_SPI 199 IRQ_TYPE_LEVEL_HIGH>,
                &lt;GIC_SPI 186 IRQ_TYPE_LEVEL_HIGH>,
                &lt;GIC_SPI 187 IRQ_TYPE_LEVEL_HIGH>,
                &lt;GIC_SPI 196 IRQ_TYPE_LEVEL_HIGH>,
                &lt;GIC_SPI 197 IRQ_TYPE_LEVEL_HIGH>;
    interrupt-names = "tx_1", "tx_2", "tx_3", "tx_4", "rx_1", "rx_2", "rx_3", "rx_4";
    <strong>
    pruss2_emac0: ethernet-mii0 {
        compatible = "atemsys";
        atemsys-Ident = "ICSS";
        atemsys-Instance = <0x3>;
        status = "okay";
        phy-handle = &lt;&pruss2_eth0_phy_atemsys>;
        pruss2_eth0_phy_atemsys: ethernet-phy@0 {
            reg = <0>;
        };
    };
    
    pruss2_emac1: ethernet-mii1 {
        compatible = "atemsys";
        atemsys-Ident = "ICSS";
        atemsys-Instance = <0x4>;
        status = "okay";
        phy-handle = &lt;&pruss2_eth1_phy_atemsys>;
        pruss2_eth1_phy_atemsys: ethernet-phy@1 {
            reg = <1>;
        };
    };</strong>
};
</code></pre>

# AM335x
Add the following to the end of file `am335x-pru-uio.dtsi`
```
// acontis changes
            
&gpio2 {
    status = "disabled";
};
            
&gpio3 {
    status = "disabled";
    compatible = "acontis,device";
            
    interrupt-parent = <&intc>;
    interrupts = <22>, <23>;
};
            
&gpio0 {
    pinctrl-0 = <&pruss_mdio_default>
    pinctrl-names = "default";
    status = "okay";
};
            
&gpio1 {
    pinctrl-0 = <&pruss_eth_default>;
    pinctrl-names = "default";
    status = "okay";
};
```
- `gpio2` and `gpio3` controllers are disabled, because they are accessed directly from the link layer.
- `gpio3` interrupt properties are used by atemsys to configure TTS.
- `gpio0` and `gpio1` are used to configure pin muxing for MDIO and MAC.

