***
## Introduction

* Download SDAccel - 2018.2 from
  https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/sdaccel-development-environment/2018-2.html. The file size of SDAccel 2018.2 SFD TAR/GZIP is 20.35 GB.

* Registration is required to download and install the software. The name and version of the file is https://www.xilinx.com/member/forms/download/xef.html?filename=Xilinx_SDx_2018.2_0614_1954.tar.gz

* Request for License with Xilinx by providing the Machine name, Operating System and MAC id.


Installation procedure: We install Xilinx/SDAccell 2018.2 in the /opt folder. 
unzip the downloaded file as 
```
$ tar -xvzf Xilinx_SDx_2018.2_0614_1954.tar.gz
$ chmod 777 Xilinx_SDx_2018.2_0614_1954
$ cd Xilinx_SDx_2018.2_0614_1954
```
1) Create the configuration file
```
$ ./xsetup -b ConfigGen
```
Type 1 and enter
Note the path of the Config file that will be created. By default it will be in the /root/.Xilinx/install_config.txt
```
$ sudo ./xsetup --agree XilinxEULA, 3rdPartyEULA, WebTalkTerms --batch Install --config /root/.Xilinx/install_config.txt
```
For installation on any other folder please refer 
https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_4/ug1238-sdx-rnil.pdf  Chapter 4, page 33

The above will install the software in the /opt/Xilinx folder and executes the post install tasks and completes the installation with Installation completed successfully message in the Terminal.

Next step is to copy the license file:
```
$ mkdir /opt/Xilinx/License
$ cp Xilinx.lic to /opt/Xilinx/License
```

Install libc6-dev-i386
```
$ sudo apt-get install -y libc6-dev-i386
```

Before executing SDAccel, Configure environment variables such as the below in the terminal or .bashrc

```
$ export LD_LIBRARY_PATH=$XILINX_SDX/runtime/lib/x86_64:$LD_LIBRARY_PATH 
$ export LM_LICENSE_FILE=/opt/Xilinx/License/Xilinx.lic
$ export XCL_EMULATION_MODE=sw_emu

$ source /opt/Xilinx/SDx/2018.2/settings64.sh
```
Download the fft project from github
```
$ git clone https://github.com/cablelabs/openhw-fpga-wireless.git
$ cd samples/fft
$ make all TARGETS=sw_emu DEVICES=xilinx_vcu1525_dynamic_1
```
This should compile successfully.

Execute the binary  
```
$ ./baseband_acceleration
```