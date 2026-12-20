# Setting Up an FPGA Development Environment on Ubuntu

## 1. Introduction

The goal of this project is to set up an FPGA development environment on Ubuntu using the Nexys 4 DDR development board.

I plan to use this board to learn digital logic, RTL design, computer architecture, and eventually design a RISC-V soft-core CPU.

## 2. Hardware and Software Environment

### Hardware

| Component | Specification |
|---|---|
| Development Board | Digilent Nexys 4 DDR |
| FPGA | Xilinx Artix-7 XC7A100T |
| LUTs | 63,400 |
| Flip-Flops | 126,800 |
| Block RAM | 4,860 Kbits |
| DDR2 Memory | 128 MiB |
| Host Computer Architecture | x86-64 |
| Host Computer RAM | 8 GB |
| Available Disk Space | 200 GB |
| Connection | USB-JTAG |

### Software

| Software | Version |
|---|---|
| Operating System | Ubuntu 24.04.2 LTS |
| FPGA Development Tool | Vivado ML Standard 2025.2 |
| Hardware Description Language | Verilog |

Vivado ML Standard 2025.2 is free to use and does not require a license key. It supports the Artix-7 FPGA used on the Nexys 4 DDR board.

## 3. Installing Vivado

### 3.1 Download Vivado

Download the Linux Self Extracting Web Installer from the [AMD official website](https://www.xilinx.com/support/download.html).

Open a terminal and go to the download directory:

```bash
cd ~/Downloads
```

Give the downloaded `.bin` file execution permission:

```bash
chmod +x <installer_filename>.bin
```

Run the installer:

```bash
./<installer_filename>.bin
```

Replace `<installer_filename>` with the actual file name.

### 3.2 Installation Configuration

Select the following options during installation:

- Installation Type: Download and Install Now
- Product: Vivado
- Edition: Vivado ML Standard
- Device Family: Artix-7
- Installation Directory: `$HOME/AMD`

Vitis HLS is selected by default in my installer. Vitis Model Composer and DocNav are not required for this project.

Accept the license agreements and start the installation.

### 3.3 Install Required Linux Libraries

After installation, Vivado asks the user to install the required operating system packages.

Run the following commands:

```bash
cd ~/AMD/2025.2/Vivado/scripts
sudo ./installLibs.sh
```

Root privileges are required to install these system packages.

## 4. Installing USB-JTAG Cable Drivers

Vivado does not automatically install cable drivers on Linux. These drivers are required for communication between Vivado and the FPGA board through USB-JTAG.

Go to the driver installation directory:

```bash
cd ~/AMD/2025.2/Vivado/data/xicom/cable_drivers/lin64/install_script/install_drivers
```

Run the installation script with root privileges:

```bash
sudo ./install_drivers
```

The script installs the required drivers automatically.

For more information, refer to the [Vivado Installation Guide (UG973)](https://docs.amd.com/r/2025.2-English/ug973-vivado-release-notes-install-license/).

## 5. Launching Vivado

Load the Vivado environment:

```bash
source ~/AMD/2025.2/Vivado/settings64.sh
```

Start Vivado:

```bash
vivado
```

Vivado should open its graphical user interface.

## 6. Connecting the Nexys 4 DDR Board

Connect the Nexys 4 DDR board to the computer using a Micro USB data cable.

Make sure to use the USB-JTAG programming port and turn on the board.

In Vivado, follow these steps:

1. Open Hardware Manager.
2. Click **Open Target**.
3. Select **Auto Connect**.
4. Check the detected FPGA device.

Vivado should detect the `xc7a100t` device.

## 7. Verification

The environment setup is successful if:

- Vivado starts without errors.
- The USB-JTAG cable drivers are installed.
- Hardware Manager can connect to the board.
- Auto Connect detects the `xc7a100t` FPGA device.

In my setup, Vivado successfully detected the Nexys 4 DDR board through USB-JTAG.

This confirms that the communication between the host computer and the FPGA board is working.

Bitstream programming and hardware logic execution have not been tested yet.

## 8. Next Steps

The next step is to create a simple Verilog project and verify the complete FPGA development workflow:

```text
RTL Design
    ↓
Simulation
    ↓
Synthesis
    ↓
Implementation
    ↓
Generate Bitstream
    ↓
Program FPGA
    ↓
Hardware Verification
```

My long-term goal is to design a RISC-V soft-core CPU and explore hardware-assisted security mechanisms.

## References

- [AMD Vivado Download Center](https://www.xilinx.com/support/download.html)
- [Vivado 2025.2 Installation Guide (UG973)](https://docs.amd.com/r/2025.2-English/ug973-vivado-release-notes-install-license/)
- [Nexys 4 DDR Reference Manual](https://digilent.com/reference/programmable-logic/nexys-4-ddr/reference-manual)
