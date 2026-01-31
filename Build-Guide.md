# Build Guide

> [!WARNING]
> This guide is a work in progress. Content may be incorrect or missing. Contributions are welcome.

This is a proof of concept for a modular emergency communications (EMCOMM) go-kit. The goal of this project is to make a kit that can have equipment swapped out easily without having to fabricate a new top panel. New modules can easily be modeled and implemented without impacting other components. The panel layout can also be moved between different size cases with minimal work. While this guide uses specific interior components such as the travel router and Meshtastic node, these are only for demonstration purposes. It is up to the user to decide what equipment they should put into the case to serve their specific use case.

## Not Covered In This Guide
This guide is primarily concerned with building the internal support structure, the module enclosures, and the electrical wiring. This guide does not cover:
- How to setup Raspberry Pi as an ATAK server - The author uses and recommends [OpenTakServer]([https://docs.opentakserver.io/](https://docs.opentakserver.io/))
- Building or configuring Meshtastic nodes
- Travel router setup and programming

## Print Parts
### Modules
### Structure
### Borders

## Assembly

### Foundation
The foundation of the crate consists of 3D-printed rails, connectors, and mount.

| Part                  | Quantity |
| --------------------- | -------- |
| 85mm Rail             | 6        |
| 65mm Rail             | 14       |
| 35mm Rail             | 8        |
| 5-Way Cross Connector | 5        |
| 4-Way Cross Connector | 6        |
| Sliding-L Connector   | 4        |
| Sliding-T Connector   | 4        |
| 88mm Mount            | 1        |
| 80mm Mount            | 1        |
| 57mm Mount            | 1        |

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