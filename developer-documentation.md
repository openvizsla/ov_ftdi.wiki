# Datasheets
OpenVizsla is mainly four chips connected together.
* FTDI [FT2232H](http://www.ftdichip.com/Products/ICs/FT2232H.htm) High-Speed USB FIFO ([datasheet](http://www.ftdichip.com/Support/Documents/DataSheets/ICs/DS_FT2232H.pdf))
* Xilinx [Spartan 6 LX](http://www.xilinx.com/products/silicon-devices/fpga/spartan-6/lx.htm) FPGA ([datasheet](http://www.xilinx.com/support/documentation/data_sheets/ds162.pdf))
* Micron [MT48LC16M16A2P-xx](http://www.micron.com/parts/dram/sdram/mt48lc16m16a2p-6a-it) SDRAM ([datasheet](http://www.micron.com/~/media/Documents/Products/Data%20Sheet/DRAM/256Mb_sdr.pdf))
* SMSC [USB3343](http://www.smsc.com/Products/USB/USB_Transceivers/USB334x) ULPI PHY ([datasheet](http://www.smsc.com/Downloads/SMSC/Downloads_Public/Data_Sheets/334x.pdf))

# Specifications
* Communications with the FT2232H over USB uses a proprietary USB protocol which has been implemented in [fastftdi.c](https://github.com/openvizsla/ov_ftdi/blob/master/software/host/fastftdi.c) (and elsewhere, e.g. [libftdi](http://www.intra2net.com/en/developer/libftdi/))
* The FPGA is configured using Slave SelectMAP as described in Xilinx [UG380](http://www.xilinx.com/support/documentation/user_guides/ug380.pdf) and [XAPP502](http://www.xilinx.com/support/documentation/application_notes/xapp502.pdf)
* Communications with the ULPI PHY are described in the [ULPI and UTMI+ specifications](http://www.ulpi.org/documents.html)