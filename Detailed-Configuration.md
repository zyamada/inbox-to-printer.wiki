#Detailed Configuration Information
This document outlines the options in the conf.rb configuration file and provides details descriptions on what each option does and how to properly use them. 

##$log_level
Data type: String

$log_level can be set to either "all", "error", or "none". Each level determines the type of messages that will be written to the log file. The three types of messages that are used in Inbox to Printer are:
* "system" - Messages regarding events such as system start up and shut down.
* "error" - Messages regarding errors such as being unable to connect or authenticate against and IMAP server or an email not meeting filter criteria. 
* "info" - Messages regarding most steps of the program process including successfully connecting to and authenticating against an IMAP server as well as various stages of retrieving and printing mail.  

Each level has the following properties
* "all" - All system messages, error, and info messages will be written to the log file.
* "error" - All system messages and error messages will be written to the log file.
* "none" - No messages will be written to the log file.

This setting does not affect the -v flag and output to the console via STDOUT. 


##$speedup
Data type: Boolean

If $speedup is true then the system will decrease the amount of time it waits between checking inboxes by one second per successful check. If the system is unable to check an inbox for any reason it will return to the original delay time and begin the count-down again.

##$delay
Data type: integer 

The time between checking inboxes in seconds

##@inboxes 
<table>
<tr>
    <td>Data Type</td>
    <td>Integer</td>
</tr>
<tr>
    <td>Description</td>
    <td>This array contains hash tables for each inbox that you would like to check. Each hash table has the following keys. Each hash must include each key and the hash itself needs to end in a comma.</td>
</tr>
</table>

Information for each key of the hash follows.

###:host
<table>
<tr>
    <td>Data Type</td>
    <td>String </td>
</tr>
<tr>
    <td>Description</td>
    <td>The address of the IMAP server</td>
</tr>
<tr>
    <td>Example</td>
    <td>"imap.example.com"</td>
</tr>
</table>

###:port
<table>
<tr>
    <td>Data Type</td>
    <td>String </td>
</tr>
<tr>
    <td>Description</td>
    <td>The TLS port of the IMAP server</td>
</tr>
<tr>
    <td>Example</td>
    <td>"993"</td>
</tr>
</table>

###:user
<table>
<tr>
    <td>Data Type</td>
    <td>String </td>
</tr>
<tr>
    <td>Description</td>
    <td>The username of the IMAP account</td>
</tr>
<tr>
    <td>Example</td>
    <td>"user@example.com"</td>
</tr>
</table>

###:pass
<table>
<tr>
    <td>Data Type</td>
    <td>String </td>
</tr>
<tr>
    <td>Description</td>
    <td>The password of the IMAP account</td>
</tr>
<tr>
    <td>Example</td>
    <td>"password"</td>
</tr>
</table>

###:printer
<table>
<tr>
    <td>Data Type</td>
    <td>String </td>
</tr>
<tr>
    <td>Description</td>
    <td>The name of the printer, as reported by 'lpstat -p', to print email from this account to</td>
</tr>
<tr>
    <td>Example</td>
    <td>"printer-1"</td>
</tr>
</table>

###:valid_senders
<table>
<tr>
    <td>Data Type</td>
    <td>Array of Strings</td>
</tr>
<tr>
    <td>Description</td>
    <td>An array containing strings to match against "from:" addresses. Only emails from addresses matching one or more of these strings will be printed. Supports RegEx.</td>
</tr>
<tr>
    <td>Example</td>
    <td>["valid_sender@example.com", "valid_sender@gmail.com", "myschool.edu$"]</td>
</tr>
<tr>
    <td>Notes</td>
    <td>If both :valid\_senders and :invalid\_subjects are empty, then all emails will be printed.</td>
</td>
</table>

###:invalid_subjects
<table>
<tr>
    <td>Data Type</td>
    <td>Array of Strings</td>
</tr>
<tr>
    <td>Description</td>
    <td>An array containing strings to match against subjects of incoming emails. Any emails with subject lines matching one or more of these strings will not be printed. Supports RegEx.</td>
</tr>
<tr>
    <td>Example</td>
    <td>["spam", ".iagra", "free", "^Top Secret"]</td>
</tr>
<tr>
    <td>Notes</td>
    <td>If both :valid\_senders and :invalid\_subjects are empty, then all emails will be printed.</td>
</td>
</table>

##Examples of valid configurations
Single printer with speedup. Print all emails

    $log_level = "error"
    $speedup = true
    $delay = 20
    @inboxes = [
        {
            :host  => "imap.example.com",
            :port => "993",
            :user => "printer@example.com",
            :pass => "some_password",
            :printer => "printer1",
            :valid_senders => [],
            :invalid_subjects => []
        },
    ]

Three printers with speedup. Route each inbox to its' own printer. Only print email from service@example.com

    $log_level = "error"
    $speedup = true
    $delay = 20
    @inboxes = [
        {
            :host  => "imap.example.com",
            :port => "993",
            :user => "printer1@example.com",
            :pass => "some_password",
            :printer => "printer1",
            :valid_senders => ["service@example.com"],
            :invalid_subjects => []
        },
        {
            :host  => "imap.example.com",
            :port => "993",
            :user => "printer2@example.com",
            :pass => "some_password",
            :printer => "printer2",
            :valid_senders => ["service@example.com"],
            :invalid_subjects => []
        },
        {
            :host  => "imap.example.com",
            :port => "993",
            :user => "printer3@example.com",
            :pass => "some_password",
            :printer => "printer3",
            :valid_senders => ["service@example.com"],
            :invalid_subjects => []
        },
    ]


Two printers without speedup. Route each inbox to its' own printer. Only print emails from any "from:" address, but only with subject lines containing "System Message" (we'll use negative look-arounds for an "inverse" RegEx pattern)
    
    $log_level = "error"
    $speedup = false
    $delay = 20
    @inboxes = [
        {
            :host  => "imap.example.com",
            :port => "993",
            :user => "printer1@example.com",
            :pass => "some_password",
            :printer => "printer1",
            :valid_senders => [],
            :invalid_subjects => ["^((?!System Message).)*$"]
        },
        {
            :host  => "imap.example.com",
            :port => "993",
            :user => "printer2@example.com",
            :pass => "some_password",
            :printer => "printer2",
            :valid_senders => [],
            :invalid_subjects => ["^((?!System Message).)*$"]
        },
    ]