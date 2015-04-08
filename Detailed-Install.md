# Detailed Install Guide

In this article we will be going through the process for configuring Inbox To Printer on an Debian (Specifically Ubuntu in this case) system that has just been installed. The guide is generalized to work for most systems, but all examples are for a scenario where we would be setting up a system with two HP printers.

## Setting up CUPS and adding printers to the system
First, we need to install CUPS. On a Debian system we will do:

`sudo apt-get update`

`sudo apt-get install cups cups-clients`

Now that CUPS is installed we need to install drivers. Since we are setting up HP printers in this guide, we will install the HP Linux Imaging and Printing driver sets.

`sudo apt-get install hpijs-ppds hplip`

Now that the proper drivers are installed, we will search for which drivers our printers need by using the lpinfo command.

`lpinfo --make-and-model 'LaserJet 600' -m`

You should get output that looks similiar to

    postscript-hp:0/ppd/hplip/HP/hp-laserjet_600_m601_m602_m603-ps.ppd HP LaserJet 600 M601 M602 M603 Postscript (recommended)
    postscript-hp:1/ppd/hplip/HP/hp-laserjet_600_m601_m602_m603-ps.ppd HP LaserJet 600 M601 M602 M603 Postscript (recommended)
    postscript-hp:2/ppd/hplip/HP/hp-laserjet_600_m601_m602_m603-ps.ppd HP LaserJet 600 M601 M602 M603 Postscript (recommended)


Now we'll use the lpadmin command to add our printer to the server

`lpadmin -E -p printer-1 -v socket://1.2.3.4 -m postscript-hp:0/ppd/hplip/HP/hp-laserjet_600_m601_m602_m603-ps.ppd -L "LaserJet 600" -E`

Let's verify that the printer added using the lpstat command 

`lpstat -p -l`

Should return output similar to

    printer printer-1 is idle.  enabled since Wed 08 Apr 2015 11:36:25 AM PDT

Now we will do this again for the second printer that we'd like to add.

`lpadmin -E -p printer-2 -v socket://5.6.7.8 -m postscript-hp:0/ppd/hplip/HP/hp-laserjet_600_m601_m602_m603-ps.ppd -L "LaserJet 600" -E`

Now when we check lpstat, we should output similar to the following

    printer printer-1 is idle.  enabled since Wed 08 Apr 2015 11:36:25 AM PDT
    printer printer-2 is idle.  enabled since Wed 08 Apr 2015 11:36:25 AM PDT

Now that it looks like our printers are successfully added to the server, we will verify this by creating and printing a test page. To create the test page we will

`echo "This is a test page" > test.txt`

Then to print the test page

`lp -d printer-1 test.txt`

`lp -d printer-2 test.txt`

A test page saying, "This is a test page" should now on printing on both printers. If this happened, we are successful and ready to setup Inbox to Mail