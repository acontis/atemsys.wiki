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