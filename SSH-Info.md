# SSH Setup jetson
First follow the instructions at the following website for initial boot:
https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit

Once you have booted the nano, you will need to connect a mouse, keyboard,
and monitor to it.
Create an account and password. In these instructions, I will refer to
'motorsport' as the account name. Whenever you see this, substitute your
own account name.

Next you will need to enter the settings menu, and navigate to network
settings.
In here you will need to determine which connection corresponds to the
ethernet port.
Select the wired connection corresponding to the ethernet port and open
the properties menu.

Navigate to the IPv-4 tab in the properties menu and take a screenshot
of the current settings so that you will be able to reset them if you
need to.
Once you have saved your screenshot somewhere useful, you will need to
change the DNS server assignment from 'Automatic' to 'Manual'.
From here, press the add button next to the three columns that say
'Address', 'Subnet Mask', and 'Gateway'.
Type in the row you have just created:
    In the 'Address' column:        192.168.1.3
    In the 'Subnet Mask' column:    255.255.255.0
    In the 'Gateway' column:        192.168.1.1

Save these settings.
You should now be able to ssh into the nano.
Open the SSH-Setup-PC.txt file for next steps.

# SSH Setup PC
This file assumes that you have completed the directions in the
SSH-Setup-Jetson.txt file.

Turn on the Jetson Nano by connecting it to a power supply.
You may have to wait a moment for it to boot.

Connect the Jetson Nano to your PC via an Ethernet Cable. This may require
an adaptor.

Windows Instructions:
Open Settings.
Go to Network & Internet -> Ethernet
One of the ethernet options should say 'Unknown Network' and 'no internet'
Open the dropdown menu for this option.
Take a screenshot of the current settings so that you can revert them later.
Find the line that says 'DNS server assignment' and click the edit button on
the right.
Switch from 'Automatic' to 'Manual'.
Turn on IPv-4

Type in the boxes as they appear:
    In the 'Address' box:        192.168.1.2
    In the 'Subnet Mask' box:    255.255.255.0
    In the 'Gateway' box:        192.168.1.1
    In the 'Preferred DNS' box:  192.168.1.2
Press Save.

Open either 'Command Prompt' or 'Windows Powershell'
To make sure that you are connected to the Jetson Nano, type the command:
    ping 192.168.1.3
You should get back 4 pings, and then some stats about them. If it says
'request timed out', you will need to do some troubleshooting.

Assuming that you get pings back as expected, you are good to attempt to ssh

Type the command:
    ssh motorsport@192.168.1.3
(remember to substitute the name of your account on the Jetson Nano for 'motorsport')

You should be prompted for a password. Enter the password for the account you
set up on the Jetson Nano.
You should see a welcome message, and then have your directory changed to
'motorsport@COMPUTER_NAME~'
You are now connected through ssh to the Jetson Nano.


Linux and Mac to come. (should be quite similar to windows)

# Useful Commands
cd directoryName
    for changing directories.

exit
    to exit the current SSH session

sudo shutdown now
    to turn off the Jetson Nano

scp fileOnYourComputer motorsport@192.168.1.3:fileOnJetsonNano
    to copy a file from your computer to the Jetson Nano
    reverse the order of files to copy from the Nano to you Computer