The Chipwhisperer started as the first open hardware accesible hardware exploitation tool. 

![CW overview](https://raw.githubusercontent.com/keesj/side-channel/master/contents/ChipWhispererLite.png)

It contains a good portion of hardware(usb chip + FPGA + ADC + LNA) and software to allow different type of attacks. 

Attacks possible "out of the box" 
-DPA and SPA attacks using a built-in ADC and software
-Power glitching using a simple glitcher
-Clock glitching using clock generation

The ChipWhisperer I am using (the lite version) has it's limitation in the following:
* Relatively low ADC sampling rate (96 Mhz max) so only relatlivly slow targets can be attacked for DPA
* 3.3v volt logic level ?? check ?? 


http://newae.com/files/chipwhisperer-flyer-full.pdf