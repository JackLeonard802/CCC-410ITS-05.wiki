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
https://phoenixnap.com/kb/setup-install-squid-proxy-server-ubuntu
* Useful website with basic guide for squid installation

https://users.rowan.edu/~hnatyshin/Publications/SIGCSE08-hnatyshin.pdf
* Report written on the use of Wireshark with project examples

https://blog.pentesteracademy.com/analyzing-firmware-image-using-binwalk-a6e8277310dc
* Article on firmware extraction with binwalk

## Project Board
https://github.com/users/JackLeonard802/projects/1/views/1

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
This step did not go entirely to plan, however the outcome was not totally negative. I was unable to locate a power cord for my Amazon Echo devices, so I decided to make a capture of an Xfinity Flex Box, Which is a media/TV streaming device. I was able to send the traffic of this device through my computer by creating a mobile hotspot and then changing the network settings on the Flex Box to connect to my network. From there, I started a Wireshark capture and filtered the results by MAC address to view all of the packets being sent by this device. The first capture I did was only 15 minutes long, yet I was able to capture 3347 packets. Unfortunately I was unable to take a longer capture, and this is due to the fact that I was unable to view any traffic taken on subsequent captures.

Wireshark filter example:
* `eth.addr == ff:ff:ff:ff:ff:ff`

### Attempt firmware extraction with Binwalk on Amazon Echo
Unfortunately I was unable to find it any source of firmware images for the Xfinity device, so I was unable to attempt it binwalk extraction. If I am to undertake this project as a capstone, I will likely have to reevaluate my chosen devices to reflect the resources I am able to gather online.

## Outcome
Though I did not achieve all of the goals I set out to in this project, I would say that overall it was successful. The Wireshark capture that I was able to create was very informative and painted the beginnings of a picture of the security level of these devices. I was able to gather that the majority of the transmission sent from the Xfinity device are sent over TLS version 1.2, and virtually nothing was left in plain text. There were a certain number of SSDP packets that were sent, and from these I was able to gather that the device uses Linux as an operating system. Unfortunately I was unable to determine the version or distribution of Linux that was being used, however this is likely for the better as it proves that this device has been hardened to improve security. One thing that was concerning about the capture was the number of packets that were sent. when I took the capture, I was not streaming anything on the device, and it was sitting at the home page that shows up when you turn it on. I'm curious as to the exact contents of the package that were being sent, however because TLSv1.2 uses AES 128 encryption I was unable to decrypt any of the packets. I wish that I had been able to find a firmware image for the Xfinity device, however it seems there is no way to download these firmware updates or images online, rather I would have to create an environment to intercept the updates.