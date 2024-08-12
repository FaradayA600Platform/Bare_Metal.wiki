Welcome to the Bare_Metal wiki!

Please follow the steps to build

Toolchian
Download from Linaro website: gcc-linaro-5.4.1-2017.05-x86_64_aarch64-elf.tar.xz

Step1:

#make a600_defconfig Set environment.

Load the default CPU/memory/IP test settings

![](https://github.com/FaradayA600Platform/A600/blob/main/nonos-1.png)

Step2:

#make menuconfig

Customize the test items by using the configuration system, if needed. Users can choose “Faraday SOC IP Tests” to enter the sub-menu, and select the test items.

![](https://github.com/FaradayA600Platform/A600/blob/main/nonos-2-1.png)


![](https://github.com/FaradayA600Platform/A600/blob/main/nonos-2-2.png)


Step3:

#make

Place the output files in “$TOP_DIR/output”.

![](https://github.com/FaradayA600Platform/A600/blob/main/nonos-3.png)


Step4 : Setup terminal:

Port : Depend on user’s env.

other setting : as below

![](https://github.com/FaradayA600Platform/A600/blob/main/nonos-4.png)

Step5 : Load Image by ARM-compatible ICE

For communication between the host computer and the target system uses ARM-compatible ICE, such as CodeViser from J&D Tech. Users need a USB cable to connect the USB port connector on the ARM-compatible ICE to the USB port on the host PC.

Users should prepare the ELF file, “NonOS_QC.elf”, and follow the steps below:

*  Turn on the EVB

*  Execute CVD (Debugger tool provided by J&D) and press the “start debugging” button to enter the ICE debug mode Please check the pin-mux and 
   switch on EVB if it fails to enter the ICE debug mode.

*  Run script file Select File  Run Script File, A600_LPDDR4_Cfg_4266Mbps_20211115(w_training_2fsp).cmm, to load the default DDR setting.

![](https://github.com/FaradayA600Platform/A600/blob/main/nonos-5-1.png)
After that , you will see the nonos program is running.
![](https://github.com/FaradayA600Platform/A600/blob/main/nonos-5-2.png)


