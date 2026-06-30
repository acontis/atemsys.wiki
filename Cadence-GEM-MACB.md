This page covers the link layer GEM from Cadence. 
The link layer is built into Xilinx Zynq-7000 and Zynq Ultrascale+ SoC families, into Broadcom BCM2712 (Raspberry Pi 5) and Microchip PolarFire.

The acontis internal name for this link layer is **emllGEM**

# Zynq-7000 SoC ZC702 Evaluation Kit
<pre><code>
ethernet@e000b000 {
    compatible = <strong>"atemsys"</strong>, "cdns,zynq-gem", "cdns,gem";
    <strong>atemsys-Ident = "GEM";</strong>
    <strong>atemsys-Instance = <0x1>;</strong>
    reg = <0xe000b000 0x1000>;
    status = "okay";
    interrupts = <0x0 0x16 0x4>;
    clocks = <0x1 0x1e 0x1 0x1e 0x1 0xd>;
    clock-names = "pclk", "hclk", "tx_clk";
    #address-cells = <0x1>;
    #size-cells = <0x0>;
    phy-handle = <0xb>;
    pinctrl-names = "default";
    pinctrl-0 = <0xc>;
    phy-reset-gpio = <0x9 0xb 0x0>;
    phy-reset-active-low;
    enet-reset = <0x9 0xb 0x0>;
    phy-mode = "rgmii-id";
    xlnx,ptp-enet-clock = <0x69f6bcb>;
    local-mac-address = [00 0a 35 00 1e 53];

    ethernet-phy@7 {
        reg = <0x7>;
        device_type = "ethernet-phy";
        phandle = <0xb>;
    };
};
</code></pre>

# Zynq UltraScale+ MPSoC ZCU104 Evaluation Kit
<pre><code>
ethernet@ff0e0000 {
    compatible = <strong>"atemsys"</strong>, "cdns,zynqmp-gem", "cdns,gem";
    status = "okay";
    <strong>atemsys-Ident = "GEM";</strong>
    <strong>atemsys-Instance = <0x4>;</strong>
    interrupt-parent = <0x4>;
    interrupts = <0x0 0x3f 0x4 0x0 0x3f 0x4>;
    reg = <0x0 0xff0e0000 0x0 0x1000>;
    clock-names = "pclk", "hclk", "tx_clk", "rx_clk", "tsu_clk";
    #address-cells = <0x1>;
    #size-cells = <0x0>;
    #stream-id-cells = <0x1>;
    iommus = <0xe 0x877>;
    power-domains = <0xc 0x20>;
    clocks = <0x3 0x1f 0x3 0x6b 0x3 0x30 0x3 0x34 0x3 0x2c>;
    phy-handle = <0xf>;
    pinctrl-names = "default";
    pinctrl-0 = <0x10>;
    phy-mode = "rgmii-id";
    xlnx,ptp-enet-clock = <0x0>;
    local-mac-address = [00 0a 35 00 22 01];
    phandle = <0x61>;

    ethernet-phy@c {
        reg = <0xc>;
        ti,rx-internal-delay = <0x8>;
        ti,tx-internal-delay = <0xa>;
        ti,fifo-depth = <0x1>;
        ti,dp83867-rxctrl-strap-quirk;
        phandle = <0xf>;
    };
};
</code></pre>


# Raspberry Pi Cm5
<pre><code>
ethernet@100000 {
	<strong>compatible = "atemsys";</strong>
	<strong>atemsys-Ident = "GEM";</strong>
	<strong>atemsys-Instance = <0x1>;</strong>
	reg = <0xc0 0x40100000 0x00 0x4000>;

	#address-cells = <0x01>;
	#size-cells = <0x00>;
	interrupts = <0x06 0x04>;
	clocks = <0x48 0x49 0x33 0x1d>;
	clock-names = "pclk\0hclk\0tsu_clk";
	phy-mode = "rgmii-id";
	cdns,aw2w-max-pipe = [08];
	cdns,ar2r-max-pipe = [08];
	cdns,use-aw2b-fill;
	local-mac-address = [00 00 00 00 00 00];
	status = "okay";
	<strong>atemsys-phy-reset-gpios = <0x38 0x20 0x01>;</strong>
	<strong>atemsys-phy-reset-duration = <0x05>;</strong>
	phy-handle = <0x4a>;
	phy-reset-gpios = <0x38 0x20 0x01>;
	phy-reset-duration = <0x05>;
	phandle = <0xf9>;

	ethernet-phy@1 {
		reg = <0x01>;
		brcm,powerdown-enable;
		<strong>#interrupt-parent = <0x38>;</strong>
		<strong>#interrupts = <0x25 0x08>;</strong>
		phandle = <0x4a>;
	};
};
</code></pre>