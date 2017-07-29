Welcome to the AllAboutNeowayM590 wiki!


# Quick start

Check the module version
<pre><code>
>ATI
NEOWAY
M590
REVISION 01.30d

OK</code></pre>

Attached to the network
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
>AT+CMGS="06********"
> Hello world (Ctrl+Z)
+CMGS: 107

OK</code></pre>




# Summary
Coming soon

# Neoway M590 hardware review
Coming soon

# Useful datasheets to download

[https://github.com/Antony76/AllAboutNeowayM590/tree/master/datasheet](https://github.com/Antony76/AllAboutNeowayM590/tree/master/datasheet)

# Setup to send SMS from several platforms

## Linux computer
Coming soon

## Arduino
Coming soon

## Raspberry pi

Neoway M590 GSM/GPRS module is connected to the raspberry pi via the serial port TX, RX. However, the default serial port on Raspberry Pi is occupied by the system console. To connect the module to Raspberry’s serial port you will need to edit the file /boot/cmdline.txt and remove the part console=/dev/ttyAMA0,115000. Reboot is required.

Please note, this HAT takes over the Raspberry Pi's hardware UART to send/receive data to and from the GSM/GPRS module. So, if you need to use the RX/TX pins with a console cable, you cannot also use this HAT. Instead, you'll have to use a HDMI monitor and keyboard to log in, or use vnc or ssh to connect over the network to your Pi.

Coming soon
