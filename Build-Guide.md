
> [!WARNING]
> This guide is a work in progress. Content may be incorrect or missing. Contributions are welcome.

This is a proof of concept for a modular emergency communications (EMCOMM) go-kit. The goal of this project is to make a kit that can have equipment swapped out easily without having to fabricate a new top panel. New modules can easily be modeled and implemented without impacting other components. The panel layout can also be moved between different size cases with minimal work. While this guide uses specific interior components such as the travel router and Meshtastic node, these are only for demonstration purposes. It is up to the user to decide what equipment they should put into the case to serve their specific use case.

## Not Covered In This Guide
This guide is primarily concerned with building the internal support structure, the module enclosures, and the electrical wiring. This guide does not cover:

- How to setup Raspberry Pi as an ATAK server - The author uses and recommends [OpenTakServer]([https://docs.opentakserver.io/](https://docs.opentakserver.io/))
- Building or configuring Meshtastic nodes
- Travel router setup and programming

## Print Parts

Download [CommCrate_v0.1.zip](https://github.com/emerson000/CommCrate/releases/download/v0.1/CommCrate_v0.1.zip) to get all of the STL files.

### Modules

Modules are the enclosures for individual components. Each module typically consists of a top and bottom piece that snap together. Print quantities depend on your specific configuration.

| File Name | Description | Qty |
|-----------|-------------|---------------|
| Mdoule-CenterPanelTop-Ethernet2-SMA2.stl | Center panel top with 2 Ethernet ports and 2 SMA connectors | 1 |
| Module-CenterPanelBottom.stl | Center panel bottom piece | 1 |
| Module-FanTop.stl | Fan module top cover | 2 |
| Module-FanBottom.stl | Fan module bottom mount | 2 |
| Module-NetworkSwitchTop.stl | Network switch enclosure top | 1 |
| Module-NetworkSwitchBottom.stl | Network switch enclosure bottom | 1 |
| Module-PowerPanelTop.stl | Power panel top with switch/connector cutouts | 1 |
| Module-PowerPanelBottom.stl | Power panel bottom | 1 |
| Module-RaspberryPiTop.stl | Raspberry Pi enclosure top | 1 |
| Module-RaspberryPiBottom.stl | Raspberry Pi enclosure bottom | 1 |
| Module-SwitchBoxTop.stl | General purpose switch box top | 1|
| Module-SwitchBoxBottom.stl | General purpose switch box bottom | 1|

### Structure

Structural components form the internal framework that holds everything together. These parts create a modular grid system.

| File Name | Description | Qty |
|-----------|-------------|---------------|
| Structure-Connector4WayCross.stl | 4-way cross connector for rail intersections | 6 |
| Structure-Connector5WayCross.stl | 5-way cross connector for rail intersections | 5 |
| Structure-ConnectorSlidingL.stl | Sliding L-shaped connector for adjustable corners | 4 |
| Structure-ConnectorSlidingT.stl | Sliding T-shaped connector for adjustable joints | 4 |
| Structure-Rail35mm.stl | 35mm rail segment | 8 |
| Structure-Rail65mm.stl | 65mm rail segment | 14 |
| Structure-Rail85mm.stl | 85mm rail segment | 8 |
| Structure-RailMount57mm.stl | 57mm mounting bracket | 2 |
| Structure-RailMount80mm.stl | 80mm mounting bracket | 1 |
| Structure-RailMount88mm.stl | 88mm mounting bracket | 1 |

### Borders

Border pieces provide mounting points and support for specific case types. Choose the borders that match your case.

| File Name | Description | Qty |
|-----------|-------------|---------------|
| Pelican1400-BorderSide.stl | Side border for Pelican 1400 case | As needed |
| Pelican1400-BorderTop.stl | Top border for Pelican 1400 case | As needed |
| Rack-Strongway13inFrameLeft.stl | Side frame border for Strongway 13" rack | As needed |
| Rack-Strongway13inFrameTop.stl | Top frame border for Strongway 13" rack | As needed |


## Assembly

### Foundation
The foundation of the crate consists of 3D-printed rails, connectors, and mount.

The diagram below shows how to arrange the parts to form the foundation. The left and right arms using the sliding L and T connectors allow the crate to easily be adjusted to fit varying sized cases.

![Diagram of rails, connectors, and mounts](images/build-guide-structure.png)

## Parts List

### Power & Protection

| Item | Qty | Notes | Source | Link |
|------|-----|-------|--------|------|
| Power Supply 12V 3A | 1 | | Amazon | [Link](https://www.amazon.com/dp/B0G1YX9JCZ) |
| Powerpole Panel Mount Connector | 1 | Multiple options available | Amazon | [Option 1](https://www.amazon.com/dp/B0F4L5FYQ2) • [Option 2](https://www.amazon.com/dp/B0FJ7DCWZ1) • [Dual Port](https://www.amazon.com/dp/B097QDKJJ2) |
| Powerpole Distribution Block | 1 | | Amazon | [Link](https://www.amazon.com/dp/B07KQD9V3G/) |
| DC 12V to 5V Converter | 1 | Sold as 2-pack| Amazon | [Link](https://www.amazon.com/dp/B0BLSGDVHF) |
| Glass Fuse 15A 20mm | 1 | | McMaster-Carr | [Link](https://www.mcmaster.com/6978K783/) |
| Panel Mount Fuse Holder | 1 | | McMaster-Carr | [Link](https://www.mcmaster.com/7087K41/) |

### Switching & Controls

| Item | Qty | Notes | Source | Link |
|------|-----|-------|--------|------|
| Red LED Toggle Switch | 1 | Sold as 2-pack | Amazon | [Link](https://www.amazon.com/dp/B07T6XJF1T) |
| Toggle Switch 12V | 4 | Sold as 6-pack | Amazon | [Link](https://www.amazon.com/dp/B07MFQ4TNK) |

### Cooling

| Item | Qty | Notes | Source | Link |
|------|-----|-------|--------|------|
| Cooling Fans 80mm 12V | 2 | Sold as 2-pack | Amazon | [Link](https://www.amazon.com/dp/B082HJ7BLL/) |

### Networking & Connectivity

| Item | Qty | Notes | Source | Link |
|------|-----|-------|--------|------|
| GL.iNET GL-SFT1200 (Opal) | 1 | | Amazon | [Link](https://www.amazon.com/dp/B09N72FMH5) |
| Netgear 5-Port Switch | 1 | | Amazon | [Link](https://www.amazon.com/dp/B07S98YLHM/) |
| Category 5E Panel Mount Adapter | 2 | | McMaster-Carr | [Link](https://www.mcmaster.com/1422N17/) |
| HDMI Panel Mount Adapter | 1 | | Amazon | [Link](https://www.amazon.com/dp/B09WM99BF6) |
| USB C Pigtails | 3+ | Sold as 5-pack | Amazon | [Link](https://www.amazon.com/dp/B0F1CW4337) |
| Meshtastic Nodes | 1+ | Optional - only if using Meshtastic | Various | - |
| Raspberry Pi 5 Kit | 1 | | Amazon | [Link](https://www.amazon.com/dp/B0GD51WVS4) |

### RF / Antenna

| Item | Qty | Notes | Source | Link |
|------|-----|-------|--------|------|
| 915 MHz Whip Antenna | 1 | | Amazon | [Link](https://www.amazon.com/dp/B0D7D6866W) |
| SMA Panel Mount Female to Female Connector | 2 | Sold as 10-pack | Amazon | [Link](https://www.amazon.com/dp/B07WFLD2MX) |
| SMA Male to SMA Male Cable, 6 inch | 2 | Sold as 4-pack | Amazon | [Link](https://www.amazon.com/dp/B0CNYW6FGF) |

### Termination & Wiring

| Item | Qty | Notes | Source | Link |
|------|-----|-------|--------|------|
| Terminal Block and Strip | 1 | Sold as 2-pack | Amazon | [Link](https://www.amazon.com/dp/B07CLX1VW5/) |
| Assorted Powerpole Connectors | ? | Sold as assorted pack | Amazon | [Link](https://www.amazon.com/dp/B0FSDJNS2T) |