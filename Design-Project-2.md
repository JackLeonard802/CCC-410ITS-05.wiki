# Deliverable Statement
The ultimate goal of this topic contains two core elements related to IoT devices in my home: data extraction and data analysis. The goal of this design project is to focus on the elements of the project that I did not cover/complete in my first design project. Specifically, I will be focusing on firmware extraction and in-depth data analysis. This project will rely heavily on research to make informed decisions about my methods, as well as the use of tools such as WireShark and spreadsheets to efficiently organize and analyze large quantities of data.

# Objectives
* Meet with Instructor
* Research
* Firmware Extraction
* Data Analysis
* Demonstration


# References
https://phoenixnap.com/kb/setup-install-squid-proxy-server-ubuntu
* Useful website with basic guide for squid installation

https://users.rowan.edu/~hnatyshin/Publications/SIGCSE08-hnatyshin.pdf
* Report written on the use of Wireshark with project examples

https://blog.pentesteracademy.com/analyzing-firmware-image-using-binwalk-a6e8277310dc
* Article on firmware extraction with binwalk

https://blog.nvisium.com/intro-to-hardware-hacking-dumping-your-first-firmware
* Discusses use of firmware extraction tools, also covers extraction from hardware

https://embeddedbits.org/2020-02-20-extracting-firmware-from-devices-using-jtag/
* General firmware hardware extraction guide/JTAG usage guide

https://nse.digital/pages/guides/firmware/firmware_hacking.html
* Contains list of different firmware tools. Source contains links to documentation for each tool.

https://github.com/ReFirmLabs/binwalk
* GitHub documentation for Binwalk

https://github.com/attify/firmware-analysis-toolkit
* Firmware analysis toolkit documentation

https://gitlab.com/bytesweep/bytesweep
* Bytesweep GitLab documentation

https://github.com/craigz28/firmwalker
* Firmwalker Github documentation

https://github.com/armijnhemel/binaryanalysis-ng
* binaryanalysis-ng GitHub documentation

https://github.com/firmadyne/firmadyne
* Firmadyne GitHub documentation

https://www.tarlogic.com/blog/owasp-fstm-obtaining-iot-device-firmware/
* OWASP FSTM stage 2: Obtaining Firmware from IoT devices

https://iot4beginners.com/top-10-open-source-iot-frameworks/
https://iotdunia.com/what-is-iot-framework-list-top-10-open-source-iot-frameworks/
* Lists of 10 IoT frameworks each

https://wiki.wireshark.org/Tools
* Wireshark

https://guruchahal.medium.com/gurus-guide-to-excel-ing-as-a-network-engineer-ac38d3b9203c
* Excel

https://study.com/academy/lesson/network-traffic-analysis-flow-analysis-vs-packet-analysis.html
* Flow analysis vs. packet analysis

https://careerfoundry.com/en/blog/data-analytics/data-analysis-techniques/
* 7 useful data analysis techniques that can be pivoted to apply to this context

https://devdojo.com/kevgardner83/3-ways-of-effectively-organizing-data-for-better-analysis-and-presentation
* 3 techniques for data organization

https://www.sisense.com/glossary/data-organization/
* A methodological approach for data organization

https://www.questionpro.com/blog/data-organization/
* Includes a breakdown of best practices for data organization

# Project Board
https://github.com/users/JackLeonard802/projects/2/views/1

# Tasks

## Meet with Instructor
One of the biggest takeaways from my meeting with Joe was an analogy that he gave me for taking a more methodical approach to my project. This is what I will refer to as the "script analogy". The idea of this workflow is to identify an input for my project, the processes that I will use on that input to manipulate it towards my goals, and a standard output of my process. As with any script, there are multiple versions of this workflow to consider, with each of the three steps mentioned above being subject to change and be manipulated. The most important step of this framework is to compare the outputs of each process to identify variance, which will in turn give me a more precise perspective of the results.

Another important topic we discussed was the usefulness of frameworks for my work. It is likely that there are frameworks present for IoT devices that can be used to verify the compliance of these systems in terms of security. Of course, the big question here is whether there are frameworks. On that note, there is also a question of if I can even use any existing frameworks to my advantage. I will need to examine the validity of any frameworks I come across, as well as their sources. The biggest advantage of using frameworks is that it will cut down on the amount of work I have to do. For example, if I am required to build my own framework it would take up much more of my project time that could otherwise be directed towards testing and other research.

## Research
### Sub-tasks
* Firmware: Tools
* Firmware: Sources
* Firmware: Devices
* Firmware: Techniques
* Data Analysis: Tools
* Data Analysis: Organizational Techniques
* Data Analysis: Analysis techniques
* IoT Frameworks

To say my research was fruitful is an understatement. In this objective, I completed nearly every subtask I had set for myself and was left with almost twenty sources to reference over the course of my project’s completion. although I was able to find the most resources for firmware tools, I feel that my research surrounding data analysis techniques and organization was most useful in establishing a methodology for which to analyze and present my findings. Additionally, I was able to find a number of different IoT frameworks to reference during my analysis, which helped to lend me a more comprehensive understanding of how these devices operate. Of course, I would have been left helpless without references for IoT data extraction techniques, which gave me an understanding of the tools at my disposal which I could use, as well as how to use them effectively and efficiently. Please refer to my updated references list for the sources I have used over the course of my project.

## Firmware Extraction
### Sub-tasks
* Select tools
* Select device/firmware
* Extract firmware
* Perform light analysis

Conceptually, I expected this portion of the project to take up the most amount of time. However, I was pleasantly surprised with how easy the process actually was when simply extracting the firmware and navigating the resulting file system. I opted to use binwalk as my extraction tool because it is one of the ones that comes built into Kali Linux, which is the system I used to conduct previous work on my capstone. Also, it is one that I had found used in a number of examples of extraction from my research. for this project I looked for a firmware image for the devices in my home, however after unsuccessful attempts to find firmware downloads on manufacturer websites or intercept updates sent from the Internet, I decided to look for firmware images for devices not in my possession. I was able to find a firmware image for an ASUS router, specifically the RT-AC5300, and I used this to conduct investigation using binwalk. For the sake of organization, you can find a breakdown of the filesystem in the Data Analysis section of this document.

### Notable Commands Used

* `unzip FW_RT_AC5300_300438648377.zip`
* `binwalk -e FW_RT_AC5300_300438648377.trx` -e extracts filesystem to _FW_RT_AC5300_300438648377.trx.extracted
* `ls -la` lists all files in directory as well as basic file information including type, permissions, and size
* `find . -type f | sed -e 's/.*\.//' | sed -e 's/.*\///' | sort | uniq -c | sort -rn` recursively scans for all filetypes in given directory and sorts by extension count

## Data Analysis
### Sub-tasks
* Select tools
* Select techniques
* Organize network traffic
* Organize extracted firmware data
* Interpret findings

This section is the real meat of the project. Given that I was conducting data analysis on two very different sources, I had assumed that I would need to use two entirely different data analysis techniques in order to accurately portray my findings. However, I found that some techniques can be transposed into other applications in order to provide a cohesive view of the process as a whole. The tools I used for this section of the project we're mainly Wireshark, and Excel. Give them my resources at certain points in the project, at times I did use the MacOS spreadsheet processing program which is called Numbers. between these two spreadsheet programs, I found that while numbers is often easier to use, Microsoft Excel provides a plethora of features that are not present or difficult to find in numbers. For example, while both programs can handle a CSV file, Excel was able to interpret a space delimited text file and create a chart automatically. This proved very useful during the data extraction portion of my project, where I largely resorted to copying the outputs of commands from my VM directly into files on my host system. I found that the data I analyzed was largely quantitative, but pointed to qualitative artifacts of these systems providing the data.

### Network Traffic Analysis
![](https://github.com/JackLeonard802/CCC-410ITS-05/blob/main/docs/Screenshot%202022-11-14%20at%2010.40.34%20PM.png)

Here you can see a basic breakdown of the network traffic from the Wireshark capture I used in Design Project 1. For this demonstration, I opted to sort packets by protocol, and display their counts in the form of a pie chart. As you can see in the image TCP is the most prevalent protocol out of the 3300 or so packets captured by Wireshark. This is followed up very closely by TLS packets which demonstrates that a great deal of the Internet traffic transmitted by the device was encrypted. There are also other specific protocols visible in the graph including ICMP, SSDP, and DNS.

![](https://github.com/JackLeonard802/CCC-410ITS-05/blob/main/Screenshot%202022-11-14%20at%2010.49.47%20PM.png)

Using Wireshark for packet analysis I dug into the ICMP packets and found that this was simply the device pinning the gateway. Upon analysis of one of the TCP packets transmitted to an IP address over port 8080 using shodan.io I was able to see that the device was communicating with what is likely a Comcast data center in Chicago. I attempted to translate the hex bytes and the TCP payload to no avail, so I am unsure as to the purpose of this communication exactly.

### Firmware Extraction Analysis

![image](https://user-images.githubusercontent.com/71239122/201825570-9a402e45-f989-4a6b-9505-94befc27b19b.png)
For a large portion of this project, I was able to use the Kali Linux command line interface in order to dig deep to understand the inner workings of this firmware image which I had extracted. Upon first extracting this file, I was greeted with three separate files and a single directory. It became evident that this device used a squash FS file system Given the presence of a file titled 1BE6DC.squashfs and a directory titled squashfs-root. There were also two files titled 1C, one of which was compressed with 7zip. it is notable that I was able to extract the uncompressed 1C file into its own file system using Binwalk. However, I spent most of my time poking around these squashfs-root directory. Here you can see a breakdown of the permissions given to each file using `ls -la`.

![image](https://user-images.githubusercontent.com/71239122/201826400-e6f32efc-8870-4b34-803f-298e091b8b97.png)
Here you can see an example output of the command ` find . -type f | sed -e 's/.*\.//' | sed -e 's/.*\///' | sort | uniq -c | sort -rn`. This command proved to be very useful when extrapolating data to Excel spreadsheets, as the space delimited format was able to be interpreted as a chart by excel. This allowed me to easily create a pie chart based on this data which helped to put into perspective the types of files that are present within this file system.

![image](https://user-images.githubusercontent.com/71239122/201827136-38fb5a4f-ed28-4b75-ac27-39373056f4ec.png)
This is the pie chart that I createed based off of the results of the previous command. One thing that is especially notable is the large presence of PNG files present on the device. From what I understand this device does have a web interface, as I was able to find a www directory, and there is large presence of  HTML files, and some XML files. As is expected, there are also a number of config files, And it appears that Python, CSS, and JavaScript are utilized by this device.

![image](https://user-images.githubusercontent.com/71239122/201827984-c061dcfe-8cd6-42e4-afd4-1d881c8f6998.png)
Here's an example of a familiar file structure that I was able to find within the extracted image. As you can see, I am in a user directory, and we can see a list of directories such as bin, etc, lib, sbin, and tmp. I took a quick look at these directories, however I did not find anything particularly notable (yes, I looked for /etc/passwd. No, I did not find it).



## Outcome
At the end of the day, I'm very satisfied with the outcome of this project. I'm glad I took the time to research the topics that I would be investigating practically, as I feel I was much more prepared than I would have been had I not done so. I'm also very glad that I was able to successfully carry out a firmware extraction. Granted, this would have been much more satisfying had I extracted an image from the hardware in my possession, however I'm content with the results nonetheless. I hope to continue to investigate this firmware to see if I can extract more artifacts that may lend better insight into how the system functions and what protocols may be in place to ensure standard operation. I also find that my endeavors in investigating the Wireshark packets were quite successful, and despite the little data that I was able to gather I feel that it is significant in understanding how these devices interact on the Internet. On the topic of data structuring and organization, I feel that this project certainly honed my skills in Excel, And I will be able to apply the methods that I have learned more efficiently in the future. I will say that I spent less time on certain aspects of this project than I should have, however I feel that the aspects I did spend more time on such as research and learning how to use spreadsheets will help me to better interpret my findings in the future and birth meaningful insight into the results I acquire.