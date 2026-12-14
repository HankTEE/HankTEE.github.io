I recently came into possession of an IBM PS2 55SX system. I got the system for parts for under 40 Dollars. When I first powered the system on nothing happened. 
The PC was missing it's RAM, ESDI hard drive, and came without any software or reference disk. After some testing I discovered that the power supply was defective.
The Power supply in the 55SX is a switch-mode PSU and has several output voltages. After replacing all the output filtering capacitors The supply output was more 
stable but still off. After some more inspection I discovered that the timing circuit used to drive the switching transformer was constructed in a way that used the 
RC time constant for some electrolytic capacitors on the board. After replacing the electrolytics for ceramic capacitors the PSU worked fine. Next I ordered 8 MiBs 
of RAM in two 4 MiB sticks for the system. After I got the RAM I discovered that the 55SX is designed to use 75 nano-seconds or slower RAM. The RAM I ordered was 70
nano-seconds. After some looking online I found out that IBM uses a 4-bit code to tell the system what speed the RAM is. I changed the connection on the RAM so that 
the 55SX read the code for 80 nano-seconds (0b0000) instead of 70 nano-seconds (0b0001) is read. After that the system booted fine and passed the ram check. 
I then ordered a 60MiB ESDI drive for the system and recapped it. The first one melted. on attempt two the drive was recongized by the system and booted into DOS. 
I installed Borderlands C++ on the drive and everything works flawlessly. 
I also discovered that the drive I fixed contained a windows partition that I'm going to try to fix at some point.

fixing PSU ![NB IMG Error]({{ '/Assets/PSU-Repair.jpg' | relative_url }})
Mother Board Recap![NB IMG Error]({{ '/Assets/Board-Recap.jpg' | relative_url }})
PS2 gutted ![NB IMG Error]({{ '/Assets/Gutted.jpg' | relative_url }})
DOS boot ![NB IMG Error]({{ '/Assets/Boot.jpg' | relative_url }})
Borderlands C++ ![NB IMG Error]({{ '/Assets/Borderlands.jpg' | relative_url }})
PS2 and Reference Disk ![NB IMG Error]({{ '/Assets/Ref-Disk.jpg' | relative_url }})
