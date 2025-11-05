# High Performance Wireless Mesh Network

A medium-scale (kilometer-range) wireless mesh network implementation combining inexpensive OpenWRT-supported access points with enterprise-grade Ubiquiti airMAX equipment. This project delivers robust internet connectivity capable of serving video streaming clients while maintaining low infrastructure costs.

## Overview

This project creates a hybrid mesh network architecture that leverages the strengths of both enterprise and consumer-grade equipment:

- **Backbone Layer**: Ubiquiti airMAX equipment provides high-speed point-to-multipoint (PtMP) connectivity
- **Access Layer**: OpenWRT-enabled access points provide mesh routing and client connectivity
- **Gateway Layer**: Dedicated gateway nodes with traffic optimization and internet connectivity

![Network Diagram](https://github.com/AlverGant/mesh_2.0/blob/master/mesh2.0.svg)

[Edit Diagram](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Mesh%202.0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FAlverGant%2Fmesh_2.0%2Fmaster%2FMesh%25202.0)

## Features

### Backbone Nodes
- High-speed connectivity to selected access points with point-to-multipoint topology (PtMP)
- VLAN-based traffic isolation between mesh and management traffic
- Transparent to mesh routing (invisible to mesh traffic)

### Access Points
- Entry points for non-mesh clients (smartphones, tablets, streaming devices)
- Seamless roaming support (802.11r) - clients roam freely between access points
- Dynamic mesh routing using B.A.T.M.A.N. Advanced protocol
- Traffic automatically routed through highest throughput paths

### Gateway Nodes
- Internet connectivity for all network clients
- Smart Queue Management (SQM) to reduce bufferbloat and minimize latency
- Integrated adblocking to improve traffic efficiency
- High availability through multiple gateway support
- SNMP monitoring integration

## Supported Hardware

### Access Points
- **TP-Link WR-1043ND v3** - Full-featured mesh node with USB support
- **TP-Link WDR-3600** - Dual-band mesh node
- **TP-Link Archer C50** - Affordable dual-band option
- **TP-Link WR-740N v4/v5** - Budget mesh nodes
- **MikroTik RB433/RB433AH** - RouterBoard with advanced features

### Gateway
- **x86/x64 Systems** - PC-based gateways for maximum performance

### Backbone (not included in this repository)
- Ubiquiti airMAX equipment (separately managed)

## Architecture

### Mesh Protocol
- **B.A.T.M.A.N. Advanced V** - Layer 2 mesh routing protocol with dynamic path optimization
- **Alfred** - Network monitoring and visualization daemon
- **802.11r Fast Roaming** - Seamless client handoff between access points

### Network Configuration
- Mesh operates on 5GHz (802.11ac/n) for maximum throughput
- Client access can be dual-band (2.4GHz + 5GHz)
- VLAN segmentation for management traffic
- DHCP with customizable address pools
- DNS with upstream forwarding

## Prerequisites

### System Requirements
- Ubuntu/Debian-based Linux system for firmware generation
- At least 20GB free disk space
- Internet connection for downloading dependencies

### Required Packages
The `batman_firmware_generator.sh` script will automatically install:
- Build tools (gcc, make, binutils, etc.)
- OpenWRT/LEDE build dependencies
- Git for source code management

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/AlverGant/mesh_2.0.git
cd mesh_2.0
```

### 2. Configure Your Network

Edit `mesh_configs.cfg` to customize your deployment:

```bash
# Define number of nodes (excluding gateway)
numberofnodes='5'

# Assign device types to nodes
declare -r -A devicetype=(
  [gateway]="x86"
  [node-1]="wr740v5"
  [node-2]="wdr3600"
  [node-3]="archerc50"
  [node-4]="wr740v4"
  [node-5]="wr1043ndv3"
)

# Configure network settings
declare -r -A net_config=(
  [domain]=mesh.tvg
  [lan_ip]=10.61.34.254
  [lan_netmask]=255.255.255.0
  # ... additional settings
)

# Set mesh parameters
declare -r -A mesh_config=(
  [ssid]=users_wlan
  [wpa2key]=your_secure_password_here
  [batman_routing_algo]=BATMAN_V
  # ... additional settings
)
```

### 3. Configure Radio Settings

In `mesh_configs.cfg`, adjust radio settings:

```bash
# Enable/disable radios (0=enabled, 1=disabled)
radio2G_disable='1'  # Disable 2.4GHz for mesh
radio5G_disable='0'  # Enable 5GHz for mesh

# Enable/disable adhoc mesh interfaces
adhoc2G_disable='1'
adhoc5G_disable='0'

# Set channels
radio2G_channel='6'
radio5G_channel='40'
```

### 4. Set GPS Coordinates (Optional)

For network monitoring and visualization, configure node locations:

```bash
declare -r -A gps_coordinates=(
  [node-1]="node1,[-23.564694,-46.652322]"
  [node-2]="node2,[-23.563990,-46.653190]"
  # ... additional coordinates
)
```

### 5. Generate Firmware Images

Run the firmware generator script:

```bash
./batman_firmware_generator.sh
```

This script will:
1. Download OpenWRT/LEDE image builder or source code
2. Generate custom firmware for each device
3. Output firmware files to the `./firmwares/` directory

**Build modes:**
- `build` - Fast: Uses pre-built image builder (recommended)
- `compile` - Slow: Compiles from source (for custom kernel options)

### 6. Flash Devices

#### For TP-Link and other web-flashable devices:
1. Access device web interface (usually http://192.168.0.1 or http://192.168.1.1)
2. Navigate to firmware upgrade section
3. Upload the generated `.bin` file from `./firmwares/`
4. Wait for device to reboot

#### For x86 Gateway:
1. Write image to USB drive or disk:
```bash
gunzip firmwares/lede-*-x86-64-combined-ext4.img.gz
dd if=firmwares/lede-*-x86-64-combined-ext4.img of=/dev/sdX bs=4M
```
2. Boot the gateway from the disk

### 7. Gateway Setup (Optional)

For gateway-specific configuration, see `install-gateway-openwrt.txt` for detailed compilation instructions.

## Configuration

### Post-Installation Configuration

After flashing, each device can be accessed via:
- **SSH**: `ssh root@<device-ip>`
- **Web Interface (LuCI)**: `http://<device-ip>` (on devices with LuCI installed)

Default credentials are typically:
- Username: `root`
- Password: As configured in `mesh_configs.cfg`

### Monitoring Setup

To enable network monitoring with Observium:

1. Configure SNMP on all nodes (automatically included in firmware)
2. Run the monitoring setup script:
```bash
./observium_monitor_with_batman_install.sh
```

This installs and configures:
- Observium network monitoring
- Alfred network visualization
- Graphviz for topology diagrams

### Verify Mesh Operation

On any mesh node, check B.A.T.M.A.N. status:

```bash
# Check mesh neighbors
batctl n

# Check mesh originator table (all mesh nodes)
batctl o

# Check throughput estimates
batctl gwl

# View batman interface status
batctl if
```

### View Network Topology

Alfred can generate network topology visualizations:

```bash
# On a monitoring node with Alfred running:
alfred -r 64 > topology.dot
./render_graphvis_dot_file.py topology.dot topology.png
```

## Network Services

### Integrated Services

Each gateway node includes:

1. **SQM (Smart Queue Management)**
   - Reduces bufferbloat
   - Configurable bandwidth limits
   - Optimized for video streaming and VoIP

2. **Adblock**
   - Reduces bandwidth consumption
   - Improves page load times
   - Managed via LuCI interface

3. **SNMP Monitoring**
   - Compatible with Observium, LibreNMS, etc.
   - Provides interface statistics, traffic graphs
   - Custom GPS location support

### DHCP and DNS

The gateway provides:
- DHCP server with customizable lease times
- Local DNS with upstream forwarding
- Optional MAC address filtering

## Project Structure

```
mesh_2.0/
├── README.md                          # This file
├── mesh_configs.cfg                   # Main configuration file
├── batman_firmware_generator.sh      # Firmware generation script
├── mesh_functions.sh                  # Helper functions for build process
├── install-gateway-openwrt.txt       # Gateway compilation guide
├── observium_monitor_with_batman_install.sh  # Monitoring setup
├── alfred.sh / alfred.service         # Alfred daemon files
├── render_graphvis_dot_file.py       # Topology visualization script
├── mesh2.0.svg / mesh2.0.png         # Network diagram
├── archerc50/                         # Device-specific configs
├── rb433/
├── wdr3600/
├── wr1043ndv3/
├── wr740v4/
├── wr740v5/
└── x86/                               # Gateway configs
```

## Troubleshooting

### Common Issues

**Mesh nodes not seeing each other:**
- Verify all nodes are on the same channel
- Check that adhoc interfaces are enabled
- Ensure batman-adv module is loaded: `lsmod | grep batman`
- Check firewall rules aren't blocking mesh traffic

**No internet on client devices:**
- Verify gateway has WAN connectivity
- Check batman gateway mode: `batctl gw_mode`
- Ensure DHCP is running on gateway
- Check routing table: `ip route`

**Slow performance:**
- Check mesh link quality: `batctl o` (look at throughput values)
- Verify SQM settings match actual bandwidth
- Consider reducing maximum transmission power on congested channels
- Check for interference using `iwlist scan`

**Cannot access LuCI interface:**
- Some devices (wr740v4/v5) don't include LuCI by default to save space
- Use SSH for configuration: `ssh root@<device-ip>`
- Or reflash with LuCI packages added to the package list

## Advanced Configuration

### Custom Package Lists

Modify the `packages` array in `mesh_configs.cfg` to add or remove packages:

```bash
declare -r -A packages=(
  [your-device]="alfred batctl kmod-batman-adv luci your-custom-package"
)
```

### VLAN Configuration

For advanced VLAN setups, edit device-specific configuration files in the respective device directories (e.g., `wdr3600/`, `archerc50/`).

### Multiple Gateways

To enable multiple gateways for redundancy:
1. Configure multiple nodes as gateways in `mesh_configs.cfg`
2. Each gateway should have its own internet connection
3. Batman will automatically load-balance across available gateways

## Contributing

Contributions are welcome! Please feel free to:
- Submit bug reports and feature requests via GitHub Issues
- Fork the repository and submit pull requests
- Improve documentation
- Share your deployment experiences

## License

This project is provided as-is for educational and deployment purposes. Please ensure compliance with local wireless regulations and frequency usage laws in your jurisdiction.

## References

- [B.A.T.M.A.N. Advanced Documentation](https://www.open-mesh.org/projects/batman-adv/wiki)
- [OpenWRT Documentation](https://openwrt.org/docs/start)
- [802.11r Fast Roaming](https://en.wikipedia.org/wiki/IEEE_802.11r-2008)
- [Ubiquiti airMAX](https://www.ui.com/airmax/)

## Contact

For questions and support, please open an issue on GitHub.

---

**Note**: This is a technical project requiring networking knowledge. Ensure you understand mesh networking concepts, wireless regulations, and Linux system administration before deployment.
