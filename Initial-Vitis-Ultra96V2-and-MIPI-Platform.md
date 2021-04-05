# Initial Vitis Ultra96V2 and MIPI Platform

Before deploying Vitis-AI applications in the Ultra96-V2 board, one needs to configure a suitable Vitis Platform for the board. In this case, [this Vitis-AI tutorial](https://github.com/Xilinx/Vitis-AI-Tutorials/tree/Vitis-AI-Custom-Platform) was followed in order to obtain the platform, as not only was it specific for our board, but it did also implement the hardware connection to the camera via MIPI. Although older versions of the IP-Cores and DPU kernel are used, this can be an initial version and can be updated later on.

The local machine used for this was Ubuntu 18.04.02.

## Prerequisites
 - [Xilinx Design Tools (Vivado design suite and Vitis unified software platform), version 2019.2](#how-to-install-the-xilinx-design-tools)
 - [Board files for Ultra96-V2 installed](#how-to-install-the-ultra96-v2-board-files)
 - PetaLinux SDK, version 2019.2
 - [Xilinx CSI2 RX MIPI IP License](#how-to-install-the-mipi-controller-ip-license)
 - The Ultra96-V2 board
 - Power supply for Ultra96-V2 board
 - A blank, FAT32 formatted microSD card

### How to install the Xilinx Design Tools
- Download the [Xilinx Unified Installer 2019.2: Linux Self Extracting Web Installer](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/2019-2.html)
- Sign in and fill your information, and proceed with the download
- From the directory where it was saved, allow execution permits to the installer `chmod +x Xilinx-Unified_2019.2_1106_2127_Lin64.bin`
- Run the installer `sudo ./Xilinx-Unified_2019.2_1106_2127_Lin64.bin`
- Sign in in your account, and accept all terms and conditions
- Choose to install Vitis (this also includes Vivado)
- Make sure UltraScale+ is selected in the installation of the devices
- Make any changes if you do not wish it to install in the default directory, accept and install (this will take a while)
- After the installation has finished, you can source both Vivado and Vitis as `source {}/Xilinx/Vivado/2019.2/settings64.sh` and `source {}/Xilinx/Vitis/2019.2/settings64.sh`
- If you choose to generate a .desktop file in order to run the applications easier and your local machine is not in English, you might want to include `env LANG="en_US.utf8" LC_ALL="en_US.utf8"` before the path to the executable at the Exec in order to avoid trouble with the decimal separator. 

### How to install the Ultra96-V2 board files


### How to install the MIPI Controller IP License

#### Obtain your license
- Access the [Xilinx Product Licensing Site](http://www.xilinx.com/getlicense)
- Sign in and fill the form with your information
- Choose "Search now" in "Evaluation and No Charge Cores" 
- Search for "MIPI", and choose "LogiCORE, MIPI CSI-2 Rx Controller, Evaluation License"
- Select and Add
- Select the new license and Generate Node-Locked License
- Cover your host information (Name, operating system, ID type and value. If needed, you can look this up in the Vivado License Manager)
- Click next, next, and accept the terms and conditions
- Download your license directly from the Xilinx Product Licensing Site or from the email from Xilinx

#### Install your license
- Open the Vivado License Manager by executing the vlm script in {}/Xilinx/Vivado/{version}/bin
- Click Load License and Copy License, choose the downloaded file (Xilinx.lic), it will automatically be copied to ~/.Xilinx/, so it can be moved or deleted after this step
- In case you need to check your host information for the license generation, click View Host Information