# Design Project 1

## Deliverable Statement
The ultimate goal of this project contains two core elements related to IoT devices in my home: data extraction and data analysis. The data extraction portion of this project will rely on tools to extract both stored data located in the firmware of these devices and data in transit over the network that can be picked up through traffic analysis programs. These traffic analysis tools will also be used for data analysis.

## Objectives
* Finalize Device List
* Finalize Tool List
* Create ESXi Host
* Create Functional Proxy Server in VM
* Create 30-Minute Wireshark capture of Amazon Echo Traffic
* Attempt firmware extraction with Binwalk on Amazon Echo

## References

## Project Board
https://jackleonard802.atlassian.net/jira/software/projects/CDP1/boards/1

## Tasks

### Finalize Device/tool List
These aspects of my project were sidelined because they fell out of the scope of the assignment. These steps would be more applicable to my capstone as a whole, as opposed to a preliminary design project.

### Create ESXi Host
This aspect of my project was deceptively difficult due to the constraints of my environment. At my disposal, I have a Dell PowerEdge R210 ii rack server. This hardware will work for this application, however because of the age and specifications of the server, I was unable to install the most recent version of ESXi. Instead, I had to install an older version of ESXi, specifically version 5.5. The installation was simple, and I was able to do it by formatting a USB off of an ISO image using Rufus. From there I selected the USB as the installation medium in the BIOS of my server and followed the installation process using the default settings. While finalizing the installation I created a root password, and after the installation had finished I made note of the IP address of my system. Using a web browser I navigated to the IP address, and instead of being greeted with an ESXi login prompt I was presented with an ancient looking web page explaining that I needed to install a vSphere client in order to access my system. I followed the link that the page provided, and downloaded the correct version of the vSphere client to use with my system. After installation alright provided an IP address and logged into ESXi as root. I reviewed the hardware and network settings and created a user account. From there I created a new virtual machine using the default settings, and specified the version of Linux that would be installing. I downloaded a Kali Linux image from the Kali website and was able to use it to install on the new machine I had just created. the biggest challenges I faced during this step were related to the fact that I was unfamiliar with this version of ESXi, and how the process for accessing and installing virtual machines was slightly different than I have been used to.

### Create Functional Proxy Server in VM
This step of my project was relatively easy. In my Kali Linux VM, I used apt to install the latest version of the squid proxy server. From there, I edited the config file for squid and made slight changes to allow all HTTP traffic to move through the server unedited. However, I was unable to have the proxy fully operational, and was unable to restart the service using systemctl.

Commands used:
* `sudo apt-get update`
* `sudo apt-get install squid -y`
* `sudo vi /etc/squid/squid.conf`

Config file edits:
* `http_port 3218 transparent`
* `http_access allow all`

### Create 30-Minute Wireshark capture of Amazon Echo Traffic

### Attempt firmware extraction with Binwalk on Amazon Echo

## Outcome
