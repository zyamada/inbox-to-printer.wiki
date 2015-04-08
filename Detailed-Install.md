# Detailed Install Guide

In this article we will be going through the process for configuring Inbox To Printer on an Debian (specifically, Ubuntu in this case) system that has just been installed. This guide is generalized to work for most systems, but all examples are for a scenario where we would be setting up a system with two HP printers on the aforementioned Ubuntu OS. We'll be configuring Inbox To Mail to print email from one inbox to one printer, and from the other inbox to the other. 

For other non-Debian systems the install and setup process is more or less the same but the commands themselves may vary. 

##Outline
In the most basic sense, in order to use Inbox To Printer on a newly installed system you would need to do the following:

1. Install CUPS
2. Install printer drivers
3. Add printers to the system
4. Install prerequisite packages for Inbox to Printer (Ruby, Bundler, make, build-essential (Debian) /"Development Tools" group (Fedora), zlibc, zlibc-dev)
5. Clone the repo to your server
6. Install required Ruby Gems via Bundler
7. Edit conf.rb with your configuration
8. Execute the program

The following will take us through this entire process.

## Full Setup
###Step 1 - Install Cups
First, we need to install CUPS. On a Debian system we will do:

`sudo apt-get update`

`sudo apt-get install cups cups-clients`

###Step 2 - Install Printer Drivers
Now that CUPS is installed we need to install drivers. Since we are setting up HP printers in this guide, we will install the HP Linux Imaging and Printing driver sets.

`sudo apt-get install hpijs-ppds hplip`

### Step 3: Add printers to the system
Now that the proper drivers are installed, we will search for which drivers our printers need by using the lpinfo command.

`lpinfo --make-and-model 'LaserJet 600' -m`

You should get output that looks similar to:

    postscript-hp:0/ppd/hplip/HP/hp-laserjet_600_m601_m602_m603-ps.ppd HP LaserJet 600 M601 M602 M603 Postscript (recommended)
    postscript-hp:1/ppd/hplip/HP/hp-laserjet_600_m601_m602_m603-ps.ppd HP LaserJet 600 M601 M602 M603 Postscript (recommended)
    postscript-hp:2/ppd/hplip/HP/hp-laserjet_600_m601_m602_m603-ps.ppd HP LaserJet 600 M601 M602 M603 Postscript (recommended)


Now that we know what driver we need we'll use the lpadmin command to add our printer to the server

`lpadmin -E -p printer-1 -v socket://1.2.3.4 -m postscript-hp:0/ppd/hplip/HP/hp-laserjet_600_m601_m602_m603-ps.ppd -L "LaserJet 600" -E`

Let's verify that the printer was successfully added by using the lpstat command 

`lpstat -p -l`

This should return output similar to:

    printer printer-1 is idle.  enabled since Wed 08 Apr 2015 11:36:25 AM PDT

Now we will do this again for the second printer that we'd like to add.

`lpadmin -E -p printer-2 -v socket://5.6.7.8 -m postscript-hp:0/ppd/hplip/HP/hp-laserjet_600_m601_m602_m603-ps.ppd -L "LaserJet 600" -E`

When we run the same lpstat command again, we should see output similar to the following:

    printer printer-1 is idle.  enabled since Wed 08 Apr 2015 11:36:25 AM PDT
    printer printer-2 is idle.  enabled since Wed 08 Apr 2015 11:36:25 AM PDT

Remember the names of these printers as we will be using them in step 7.

###Step 3.1 - Test the printers

Now that our printers are successfully added to the server, we will verify this by creating and printing a test page. To create the test page we will execute the following command: 

`echo "This is a test page" > test.txt`

Then to print the test page:

`lp -d printer-1 test.txt`

`lp -d printer-2 test.txt`

A test page saying, "This is a test page" should now on be printing on both printers. If this happened, everything up to this point has run successfully and we're ready to setup Inbox to Mail!

###Step 4: Install prerequisite packages for Inbox to Printer

Before we actually start setting up Inbox To Printer we need to make sure we have all of the prerequisite packages installed. For us to do this we will execute the following command:

`sudo apt-get update`
`sudo apt-get install git ruby bundler make build-essential zlibc libghc-zlib-dev`

Once apt-get is finished installing the required packages, we are ready to download and install Inbox to Printer.


###Step 5: Clone the git repo to your server
To download the Inbox to Printer files to your server, simply use git to clone the repo:

`git clone https://github.com/zyamada/inbox-to-printer.git`

There should now be a folder "inbox-to-printer" in your current directory. Move into this directory  (`cd inbox-to-printer`). 

###Step 6: Install required Ruby Gems via Bundler
In order to "install" Inbox to Printer, we don't need to actually install Inbox To Printer itself, just the required Ruby libraries. We do this by executing:

`bundle install`

If you see a message that has a final output similiar to: 

    Your bundle is complete!
    Use `bundle show [gemname]` to see where a bundled gem is installed.

then you are good to go!


###Step 7: Edit conf.rb with your configuration
Now, we'll edit the configuration file to suit our printing needs. To do this, use nano, vim, emacs, or another command-line text editor to edit the file. If you are not familiar with CLI based editors, nano is the simplest to use. A quick guide to using nano can be [found here](http://mintaka.sdsu.edu/reu/nano.html)

Once our configuration file is open in our text editor, we'll proceed to fill in the blank information. The configuration file comes with blank configurations for two printers but you can add as many more as you'd like, or as few as one.

For this example, we want to:

* Only print email sent from "system@example.com" to "printer@example.com" via printer-1
* Print email from anyone with a "@example.com" or "@example.net" email address that is sent to "other_printer@example.com" via printer-2 as long as the subject line **doesn't** begin with the word "spam" or contain the phrase "top secret"

In order to do this, we will set the configuration file to be the following:

 [Note: detailed configuration information can be found here.](https://github.com/zyamada/inbox-to-printer/wiki/Detailed-Configuration)



    $delay = 20
    @inboxes = [
        {
            :host  => "imap.example.com",
            :port => "993",
            :user => "printer@example.com",
            :pass => "some_password",
            :printer => "printer1",
            :valid_senders => ["system@example.com"],
        :invalid_subjects => []
        },
        {
            :host  => "imap.example.com",
            :port => "993",
            :user => "other_printer@example.com",
            :pass => "some_other_password",
            :printer => "printer2",
            :valid_senders => ["example.com$", "example.net$"],
            :invalid_subjects => ["^spam", "top secret"]
        }
    ]

###Step 8: Execute the program
Now that the program is configured and ready to go, we can execute it. Since Inbox to Printer currently only runs in the foreground, it is helpful to run it under "screen" so that, if needed, you can do other tasks on the same system without opening a new session. If you'd like to use screen, run the following command, otherwise skip it:

`sudo apt-get install screen`

If you decided to install screen, you can run Inbox to Printer with the following command:

`screen ruby inbox-to-printer -v` 

Otherwise:

`ruby inbox-to-printer -v`

The -v switch at the end of the command tells the program to write its' log messages to the console as well as to the log file: app.log

At this point you should  have Inbox To Printer successfully configured and running. If you decided to use screen, you can press "CTRL-A" then "D" on your keyboard to detach screen from your current session and the command `screen -r` to reattach it.

Thank you for using Inbox to Printer. Good luck!