Welcome to the AllAboutNeowayM590 wiki!

![PCB](https://github.com/Antony76/AllAboutNeowayM590/blob/Fix-v0.1/docs/Raspberry_piB%2B_HAT.jpg)

## The IOTilt Raspberry pi HAT

This HAT is pretty simple but its worth going thru what pins are used for what!

The hat uses the following GPIO pins: TXD RXD and EEDATA/EECLK

###  - Serial Console Pins

Neoway M590 GSM/GPRS module is connected to the raspberry pi via the serial port TXD, RXD. However, the default serial port on Raspberry Pi is occupied by the system console. To connect the module to Raspberry’s serial port you will need to edit the file /boot/cmdline.txt and remove the part console=/dev/ttyAMA0,115000. Reboot is required.

Please note, this HAT takes over the Raspberry Pi's hardware UART to send/receive data to and from the GSM/GPRS module. So, if you need to use the RXD/TXD pins with a console cable, you cannot also use this HAT. Instead, you'll have to use a HDMI monitor and keyboard to log in, or use VNC or SSH to connect over the network to your Pi.


###  - HAT EEPROM
EEDATA/EECLK are connected to a 24C32 EEPROM that contains the name and maker of this HAT (it's not used by the Pi Kernel just yet)
**Not used right now**


# Quick start

Connect a serial terminal to the UART port
<pre><code>
$ picocom --baud 115200 /dev/ttyAMA0

picocom v1.7
 
port is        : /dev/ttyAMA0
flowcontrol    : none
baudrate is    : 115200
parity is      : none
databits are   : 8
escape is      : C-a
local echo is  : no
noinit is      : no
noreset is     : no
nolock is      : no
send_cmd is    : sz -vv
receive_cmd is : rz -vv
imap is        :
omap is        :
emap is        : crcrlf,delbs,
 
Terminal ready
AT
OK</code></pre>



Check the module version
<pre><code>
>ATI
NEOWAY
M590
REVISION 01.30d

OK</code></pre>

Attach to the network
<pre><code>
>AT+CREG?
+CREG: 0,1</code></pre>


Set SMS mode: text
<pre><code>
>AT+CMGF=1
OK</code></pre>


Set SMS protocol
<pre><code>
>AT+CSCS="GSM"
OK</code></pre>


Send text SMS. 
<pre><code>
>AT+CMGS="06**{phone number}**"
> Hello world (Ctrl+Z)
+CMGS: 107

OK</code></pre>






