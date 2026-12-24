# NETWORK CONFIGURATION FOR ALL DEVICES



#### physical wiring:  
##### Zyxel GS1900-24EP  
PORT 1  → ASUS  
PORT 2  → Management PC  
PORT 3  → Cisco ISR 1100 Gi0/1/0  
PORT 4  → Cisco Nexus 3172PQ mgmt0  
PORT 5-12  → Available AI equipment  
PORT 13-24 → Existing network (Isolated)  


#### ISR 1100  
Gi0/1/0 → Zyxel Port 3  
Gi0/1/1 → LLM01 motherboard Ethernet (RealTek) 
Gi0/1/2 → LLM02 motherboard Ethernet (RealTek)   
Gi0/1/3 → LLM03 motherboard Ethernet (RealTek)   
Gi0/1/4 → LLM04 motherboard Ethernet (RealTek)   

####
#### Nexus 3172PQ
mgmt0    → Zyxel Port 4  
QSFP+ 49 → LLM01 Mellanox ConnectX-3  
QSFP+ 50 → LLM02 Mellanox ConnectX-3  
QSFP+ 51 → LLM03 Mellanox ConnectX-3  
QSFP+ 52 → LLM04 Mellanox ConnectX-3  

```text
╔═════════════════════════════════════════════════╗  
║       NETWORK A — NORMAL ETHERNET/LAN           ║  
║                                                 ║  
║  Internet                                       ║ 
║     ↓                                           ║    
║  ASUS                                           ║  
║     ↓                                           ║    
║  Zyxel                                          ║    
║     ├── Management PC                           ║
║     ├── Nexus mgmt0                             ║
║     └── ISR                                     ║
║          ├── LLM01 normal NIC                   ║
║          ├── LLM02 normal NIC                   ║
║          ├── LLM03 normal NIC                   ║
║          └── LLM04 normal NIC                   ║
╚═════════════════════════════════════════════════╝


╔══════════════════════════════════════════════════╗
║       NETWORK B — 40GbE RoCE FABRIC              ║
║                                                  ║
║               Nexus 3172PQ                       ║
║              /   |   |   \                       ║
║            40G  40G 40G  40G                     ║
║            /     |   |    \                      ║
║          LLM01 LLM02 LLM03 LLM04                 ║
║             ConnectX-3 VPI cards                 ║
║                                                  ║
║             NO INTERNET                          ║
║             NO DEFAULT GATEWAY                   ║
║             NO ASUS                              ║
╚══════════════════════════════════════════════════╝

```
####
#### The Projected Physical Design

                         INTERNET
                            |
                         COX ISP
                            |
                      ASUS ROUTER
                       10.39.8.1
                            |
                            |
                   ZYXEL GS1900-24EP
                       10.39.8.2
                    /       |       \
                   /        |        \
              Port 1     Port 2     Port 3
                 |          |         |
                ASUS       PC         |
                                      |
                                      | Ethernet
                                      |
                              ISR Gi0/0/0
                                  or
                              ISR Gi0/0/1
                                      |
                         +------------+------------+
                         |                         |
                       ROUTING                    NAT
                         |                         |
                         +------------+------------+
                                      |
                         ISR 8-port switch
                                      |
              +-------+-------+-------+-------+
              |       |       |       |       |
            LLM01   LLM02   LLM03   LLM04   ...
            1GbE    1GbE    1GbE    1GbE

####
#### And:
                       ZYXEL PORT 4
                            |
                            |
                         Nexus 3172PQ
                         mgmt0
                            |
                         management

####
#### Simplied Diagram:
                  ASUS
               10.39.8.1
                    │
                    │
              Zyxel Port 3
                    │
              Gi0/0/1
             10.39.8.3
              Cisco ISR 1100
                    │
          ┌─────────┴──────────┐
          │                    │
       Internal              NAT
        VLANs                 │
          │                   │
      LLM PCs              ASUS
                              │
                           Internet


####
#### Then independently:
                         NEXUS 3172PQ
                      40-GbE/RoCE fabric
                    /       |       |       \
                  40G      40G     40G      40G
                   |        |       |        |
                 LLM01    LLM02   LLM03    LLM04
                ConnectX ConnectX ConnectX ConnectX
                  -3       -3      -3       -3


## ##################################################
#### The VLANS
| VLAN | Network         | Purpose        |
| ---: | --------------- | -------------- |
|   10 | `10.10.10.0/24` | Management     |
|   20 | `10.10.20.0/24` | Users          |
|   30 | `10.10.30.0/24` | Servers        |
|   40 | `10.10.40.0/24` | Lab            |
|   50 | `10.10.50.0/24` | LLM management |
|  100 | `10.100.0.0/24` | RoCE           |

***IMPORTANT: DO NOT PUT VLAN 100 through the router/NAT
| VLAN | Network         | ISR gateway  | Purpose        |
| ---: | --------------- | ------------ | -------------- |
|   10 | `10.10.10.0/24` | `10.10.10.1` | Management     |
|   20 | `10.10.20.0/24` | `10.10.20.1` | Users          |
|   30 | `10.10.30.0/24` | `10.10.30.1` | Servers        |
|   40 | `10.10.40.0/24` | `10.10.40.1` | Lab            |
|   50 | `10.10.50.0/24` | `10.10.50.1` | LLM management |
|  100 | `10.100.0.0/24` | **none**     | RoCE fabric    |


#### 
#### On the ISR1100 0/1/x
```text
ISR Gi0/1/0 → LLM01 normal NIC
ISR Gi0/1/1 → LLM02 normal NIC
ISR Gi0/1/2 → LLM03 normal NIC
ISR Gi0/1/3 → LLM04 normal NIC

Will initially be access ports in VLAN 50
```

![alt text](images/Screenshot_20260925_215709_Zyxel_4_ISR_Config.png)

That gives LLM01 somthing like this:  
IP:       10.10.50.101  
Mask:     255.255.255.0  
Gateway:  10.10.50.1  
DNS:      whatever we decide  


while its Mellanox ConnectX-3 remains:  
ConnectX-3  
10.100.0.11  
No default gateway  


![alt text](images/Screenshot_20260925_215709_Zyxel_4_ISR_Config2.png)
  


## #################################################
### Zyxel Configuration:
```shell
### Zyxel's documentation confirms that PVID determines the VLAN to which incoming untagged frames are assigned, while an untagged VLAN membership determines how that VLAN is sent out of the port.
Port 1 (To Asus RT-AX1800S)

Port 2 (Zyxel Management Port)

Port 3 (to ISR 1100 Series)
PVID:             1
Accept Frame:     ALL
Ingress Check:    Disable
VLAN Trunk:       Disable
VLAN 1:           Untagged
VLAN 10:          Excluded
### very reasonable configuration for the ISR's upstream interface if we intend the ISR WAN side to live on VLAN 1

### Better:
PVID              1
VLAN 1            Untagged
VLAN 10           Untagged
VLAN Trunk        Disabled
Ingress Check     Disabled
Accept Frame      ALL

Port 4 (To Cisco Nexus 3172PQ)

Port tagging are shown in the image below:
```
![alt text](images/Screenshot_20260922_204821_Zyxel_3_vlans_ports.png)




## #############################################
### Minicom terminal for ISR 1100 Configuration:
```shell
$ sudo minicom -b 9600 -D /dev/ttyUSB0



#######################
### Debugging Terminal:
#######################
Router>showip brief
           ^
% Invalid input detected at '^' marker.

Router>showip      
% Bad IP address or host name% Unknown command or computer name, or unable to find computer address
Router>
Router>
Router>
Router>
Router>
Router>  
Router>
Router>clear
% Type "clear ?" for a list of subcommands
Router>enable
Router#show version
Cisco IOS XE Software, Version 16.09.05
Cisco IOS Software [Fuji], ISR Software (ARMV8EB_LINUX_IOSD-UNIVERSALK9_IAS-M), Version 16.9.5, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2020 by Cisco Systems, Inc.
Compiled Thu 30-Jan-20 18:09 by mcpre


Cisco IOS-XE software, Copyright (c) 2005-2020 by cisco Systems, Inc.
All rights reserved.  Certain components of Cisco IOS-XE software are
licensed under the GNU General Public License ("GPL") Version 2.0.  The
software code licensed under GPL Version 2.0 is free software that comes
with ABSOLUTELY NO WARRANTY.  You can redistribute and/or modify such
GPL code under the terms of GPL Version 2.0.  For more details, see the
documentation or "License Notice" file accompanying the IOS-XE software,
or the applicable URL provided on the flyer accompanying the IOS-XE
software.


ROM: IOS-XE ROMMON

Router uptime is 4 weeks, 45 minutes
Uptime for this control processor is 4 weeks, 47 minutes
System returned to ROM by PowerOn
System image file is "bootflash:c1100-universalk9_ias.16.09.05.SPA.bin"
Last reload reason: PowerOn
          
          
          
This product contains cryptographic features and is subject to United
States and local country laws governing import, export, transfer and
use. Delivery of Cisco cryptographic products does not imply
third-party authority to import, export, distribute or use encryption.
Importers, exporters, distributors and users are responsible for
compliance with U.S. and local country laws. By using this product you
agree to comply with applicable laws and regulations. If you are unable
to comply with U.S. and local laws, return this product immediately.
          
A summary of U.S. laws governing Cisco cryptographic products may be found at:
http://www.cisco.com/wwl/export/crypto/tool/stqrg.html
          
If you require further assistance please contact us by sending email to
export@cisco.com.
          
          
          
Suite License Information for Module:'esg' 
          
--------------------------------------------------------------------------------
Suite                 Suite Current         Type           Suite Next reboot     
--------------------------------------------------------------------------------
FoundationSuiteK9     None                  None           None                  
securityk9
appxk9    
          
          
Technology Package License Information: 
          
-----------------------------------------------------------------
Technology    Technology-package           Technology-package
              Current       Type           Next reboot  
------------------------------------------------------------------
appxk9           None             None             None
securityk9       None             None             None
ipbase           ipbasek9         Permanent        ipbasek9
          
The current throughput level is unthrottled 
          
          
Smart Licensing Status: Smart Licensing is DISABLED
          
cisco C1111-8P (1RU) processor with 1452736K/6147K bytes of memory.
Processor board ID FGL2447L1L9
1 Virtual Ethernet interface
10 Gigabit Ethernet interfaces
4294966432 terminal lines
32768K bytes of non-volatile configuration memory.
4194304K bytes of physical memory.
2863103K bytes of flash memory at bootflash:.
0K bytes of WebUI ODM Files at webui:.
          
Configuration register is 0x2142
          
Router#
Router#
Router#
Router#
Router#
Router#
Router#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   unassigned      YES unset  down                  down    
GigabitEthernet0/0/1   unassigned      YES unset  up                    up      
GigabitEthernet0/1/0   unassigned      YES unset  down                  down    
GigabitEthernet0/1/1   unassigned      YES unset  down                  down    
GigabitEthernet0/1/2   unassigned      YES unset  down                  down    
GigabitEthernet0/1/3   unassigned      YES unset  down                  down    
GigabitEthernet0/1/4   unassigned      YES unset  down                  down    
GigabitEthernet0/1/5   unassigned      YES unset  down                  down    
GigabitEthernet0/1/6   unassigned      YES unset  down                  down    
GigabitEthernet0/1/7   unassigned      YES unset  down                  down    
Vlan1                  unassigned      YES unset  up                    down    
Router#show interfaces description
Interface                      Status         Protocol Description
Gi0/0/0                        down           down     
Gi0/0/1                        up             up       
Gi0/1/0                        down           down     
Gi0/1/1                        down           down     
Gi0/1/2                        down           down     
Gi0/1/3                        down           down     
Gi0/1/4                        down           down     
Gi0/1/5                        down           down     
Gi0/1/6                        down           down     
Gi0/1/7                        down           down     
Vl1                            up             down     
Router#
Router#
Router#
Router#
Router#
Router#show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/1/0, Gi0/1/1, Gi0/1/2
                                                Gi0/1/3, Gi0/1/4, Gi0/1/5
                                                Gi0/1/6, Gi0/1/7
10   VLAN10                           active    
20   VLAN20                           active    
30   VLAN30                           active    
40   VLAN40                           active    
50   VLAN0050                         active    
100  VLAN0100                         active    
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 
Router#
Router#
Router#show running-config
Building configuration...


Current configuration : 1250 bytes
!
! Last configuration change at 02:49:29 UTC Wed Aug 26 2026
!
version 16.9
service timestamps debug datetime msec
service timestamps log datetime msec
platform qfp utilization monitor load 80
no platform punt-keepalive disable-kernel-core
!
hostname Router
!
boot-start-marker
boot-end-marker
!
!
!
no aaa new-model
!
!
!
!
login on-success log
!         
!         
!         
!         
!         
!         
!         
subscriber templating
multilink bundle-name authenticated
!         
!         
!         
!         
!         
license udi pid C1111-8P sn FGL2447L1L9
no license smart enable
!         
diagnostic bootup level minimal
!         
spanning-tree extend system-id
!         
!         
!         
redundancy
 mode none
!         
!         
vlan internal allocation policy ascending
!         
!         
!         
!         
!         
!         
interface GigabitEthernet0/0/0
 no ip address
 negotiation auto
!         
interface GigabitEthernet0/0/1
 no ip address
 negotiation auto
!         
interface GigabitEthernet0/1/0
!         
interface GigabitEthernet0/1/1
!         
interface GigabitEthernet0/1/2
!         
interface GigabitEthernet0/1/3
!         
interface GigabitEthernet0/1/4
!         
interface GigabitEthernet0/1/5
!         
interface GigabitEthernet0/1/6
!         
interface GigabitEthernet0/1/7
!         
interface Vlan1
 no ip address
!         
ip forward-protocol nd
no ip http server
ip http secure-server
!         
!         
!         
!         
!         
!         
control-plane
!         
!         
line con 0
 transport input none
 stopbits 1
line vty 0 4
 login    
!         
!         
!         
!         
!         
!         
end       
          
Router#
Router#

### Checking Settings on the ISR 1100 Series:
Router#show interfaces GigabitEthernet0/0/1
GigabitEthernet0/0/1 is up, line protocol is up 
  Hardware is C1111-2x1GE, address is 549f.c672.da01 (bia 549f.c672.da01)
  MTU 1500 bytes, BW 1000000 Kbit/sec, DLY 10 usec, 
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive not supported 
  Full Duplex, 1000Mbps, link type is auto, media type is RJ45
  output flow-control is off, input flow-control is off
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 00:00:00, output 00:00:30, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/375/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     128876 packets input, 12959064 bytes, 0 no buffer
     Received 7898 broadcasts (0 IP multicasts)
     0 runts, 0 giants, 0 throttles 
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     0 watchdog, 120978 multicast, 0 pause input
     3346 packets output, 1251404 bytes, 0 underruns
     0 output errors, 0 collisions, 1 interface resets
     5985 unknown protocol drops
     0 babbles, 0 late collision, 0 deferred
     1 lost carrier, 0 no carrier, 0 pause output
     0 output buffer failures, 0 output buffers swapped out
Router#
Router#
Router#
Router#
Router#show cdp neighbors detail

Total cdp entries displayed : 0
Router#
Router#show arp
Router#show interfaces GigabitEthernet0/0/1 counters
Counters information is not available for GigabitEthernet0/0/1
Router#

Router#enable
Router#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area 
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override, p - overrides from PfR

Gateway of last resort is not set

Router#show ip arp
Router#show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
 All    0100.0ccc.cccc    STATIC      CPU
 All    0100.0ccc.cccd    STATIC      CPU
 All    0100.0ccc.ccce    STATIC      CPU
 All    0180.c200.0000    STATIC      CPU
 All    0180.c200.0001    STATIC      CPU
 All    0180.c200.0002    STATIC      CPU
 All    0180.c200.0003    STATIC      CPU
 All    0180.c200.0004    STATIC      CPU
 All    0180.c200.0005    STATIC      CPU
 All    0180.c200.0006    STATIC      CPU
 All    0180.c200.0007    STATIC      CPU
 All    0180.c200.0008    STATIC      CPU
 All    0180.c200.0009    STATIC      CPU
 All    0180.c200.000a    STATIC      CPU
 All    0180.c200.000b    STATIC      CPU
 All    0180.c200.000c    STATIC      CPU
 All    0180.c200.000d    STATIC      CPU
 All    0180.c200.000e    STATIC      CPU
 All    0180.c200.000f    STATIC      CPU
 All    0180.c200.0010    STATIC      CPU
Total Mac Addresses for this criterion: 20
Router#
Router#
Router#

Router#
Router#
Router#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#interface GigabitEthernet0/0/1
Router(config-if)# ip address 10.39.8.3 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)#exit
Router(config)#end
Router#
*Sep 26 04:40:09.187: %SYS-5-CONFIG_I: Configured from console by console
Router#
Router#
Router#
Router#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   unassigned      YES unset  down                  down    
GigabitEthernet0/0/1   10.39.8.3       YES manual up                    up      
GigabitEthernet0/1/0   unassigned      YES unset  down                  down    
GigabitEthernet0/1/1   unassigned      YES unset  down                  down    
GigabitEthernet0/1/2   unassigned      YES unset  down                  down    
GigabitEthernet0/1/3   unassigned      YES unset  down                  down    
GigabitEthernet0/1/4   unassigned      YES unset  down                  down    
GigabitEthernet0/1/5   unassigned      YES unset  down                  down    
GigabitEthernet0/1/6   unassigned      YES unset  down                  down    
GigabitEthernet0/1/7   unassigned      YES unset  down                  down    
Vlan1                  unassigned      YES unset  up                    down    
Router#
Router#
Router#ping 10.39.8.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.39.8.1, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/4 ms
Router#

Router>enable
Router#show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/1/0, Gi0/1/1, Gi0/1/2
                                                Gi0/1/3, Gi0/1/4, Gi0/1/5
                                                Gi0/1/6, Gi0/1/7
10   VLAN10                           active    
20   VLAN20                           active    
30   VLAN30                           active    
40   VLAN40                           active    
50   VLAN0050                         active    
100  VLAN0100                         active    
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 
Router#show running-config | section interface Vlan
interface Vlan1
 no ip address
Router#



Router#
Router#
Router#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   unassigned      YES unset  down                  down    
GigabitEthernet0/0/1   10.39.8.3       YES manual up                    up      
GigabitEthernet0/1/0   unassigned      YES unset  down                  down    
GigabitEthernet0/1/1   unassigned      YES unset  down                  down    
GigabitEthernet0/1/2   unassigned      YES unset  down                  down    
GigabitEthernet0/1/3   unassigned      YES unset  down                  down    
GigabitEthernet0/1/4   unassigned      YES unset  down                  down    
GigabitEthernet0/1/5   unassigned      YES unset  down                  down    
GigabitEthernet0/1/6   unassigned      YES unset  down                  down    
GigabitEthernet0/1/7   unassigned      YES unset  down                  down    
Vlan1                  unassigned      YES unset  up                    down    
Vlan10                 10.10.10.1      YES manual up                    down    
Vlan20                 10.10.20.1      YES manual up                    down    
Vlan30                 10.10.30.1      YES manual up                    down    
Vlan40                 10.10.40.1      YES manual up                    down    
Vlan50                 10.10.50.1      YES manual up                    down    
Router#show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/1/4, Gi0/1/5, Gi0/1/6
                                                Gi0/1/7
10   VLAN10                           active    
20   VLAN20                           active    
30   VLAN30                           active    
40   VLAN40                           active    
50   VLAN0050                         active    Gi0/1/0, Gi0/1/1, Gi0/1/2
                                                Gi0/1/3
100  VLAN0100                         active    
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 
Router#
Router#
Router#

### One machine is now connected to port 0/1/0 on the ISR
Router>show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   unassigned      YES unset  down                  down    
GigabitEthernet0/0/1   10.39.8.3       YES manual up                    up      
GigabitEthernet0/1/0   unassigned      YES unset  up                    up      
GigabitEthernet0/1/1   unassigned      YES unset  down                  down    
GigabitEthernet0/1/2   unassigned      YES unset  down                  down    
GigabitEthernet0/1/3   unassigned      YES unset  down                  down    
GigabitEthernet0/1/4   unassigned      YES unset  down                  down    
GigabitEthernet0/1/5   unassigned      YES unset  down                  down    
GigabitEthernet0/1/6   unassigned      YES unset  down                  down    
GigabitEthernet0/1/7   unassigned      YES unset  down                  down    
Vlan1                  unassigned      YES unset  up                    down    
Vlan10                 10.10.10.1      YES manual up                    down    
Vlan20                 10.10.20.1      YES manual up                    down    
Vlan30                 10.10.30.1      YES manual up                    down    
Vlan40                 10.10.40.1      YES manual up                    down    
Vlan50                 10.10.50.1      YES manual up                    up      
Router>show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area 
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override, p - overrides from PfR

Gateway of last resort is 10.39.8.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 10.39.8.1
      10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C        10.10.50.0/24 is directly connected, Vlan50
L        10.10.50.1/32 is directly connected, Vlan50
C        10.39.8.0/24 is directly connected, GigabitEthernet0/0/1
L        10.39.8.3/32 is directly connected, GigabitEthernet0/0/1
Router>
Router>
Router>

##################
### CONFIGURATION:
##################
#1
configure terminal
interface GigabitEthernet0/0/1
 ip address 10.39.8.3 255.255.255.0
 no shutdown
exit
end

#2
show ip interface brief

#3
enable
show vlan brief
show running-config | section interface Vlan
show running-config | section vlan
show running-config

#4: Adding VLANS for 4 PCs (cluster) for now:
configure terminal

interface Vlan10
 ip address 10.10.10.1 255.255.255.0
 no shutdown
exit

interface Vlan20
 ip address 10.10.20.1 255.255.255.0
 no shutdown
exit

interface Vlan30
 ip address 10.10.30.1 255.255.255.0
 no shutdown
exit

interface Vlan40
 ip address 10.10.40.1 255.255.255.0
 no shutdown
exit

interface Vlan50
 ip address 10.10.50.1 255.255.255.0
 no shutdown
exit

interface GigabitEthernet0/1/0
 switchport mode access
 switchport access vlan 50
 no shutdown
exit

interface GigabitEthernet0/1/1
 switchport mode access
 switchport access vlan 50
 no shutdown
exit

interface GigabitEthernet0/1/2
 switchport mode access
 switchport access vlan 50
 no shutdown
exit

interface GigabitEthernet0/1/3
 switchport mode access
 switchport access vlan 50
 no shutdown
exit

end


#5: Routing
configure terminal
ip route 0.0.0.0 0.0.0.0 10.39.8.1
end

#6
show ip route

#7: Configure the NAT ACL
enable
configure terminal
ip access-list standard NAT_INSIDE
 permit 10.10.10.0 0.0.0.255
 permit 10.10.20.0 0.0.0.255
 permit 10.10.30.0 0.0.0.255
 permit 10.10.40.0 0.0.0.255
 permit 10.10.50.0 0.0.0.255
exit



#8: Mark the internal VLANs as NAT inside
interface Vlan10
 ip nat inside
exit

interface Vlan20
 ip nat inside
exit

interface Vlan30
 ip nat inside
exit

interface Vlan40
 ip nat inside
exit

interface Vlan50
 ip nat inside
exit

#9: Mark the Zyxel-facing interface as NAT outside
interface GigabitEthernet0/0/1
 ip nat outside
exit

#10: Enable PAT
ip nat inside source list NAT_INSIDE interface GigabitEthernet0/0/1 overload

#11: Save configuration in Router# NOT Router(config)#
copy running-config startup-config

#12: Verify config
show ip nat statistics
show ip nat translations
show ip interface brief
ping 10.10.50.1
ping 10.39.8.1
ping 8.8.8.8

#13: Configuration of ISR:(VERIFIED):
Router>
Router>
Router>show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
udp  10.39.8.3:5075        10.10.50.101:51371    157.240.11.174:443    157.240.11.174:443
tcp  10.39.8.3:5063        10.10.50.101:59718    172.64.41.3:443       172.64.41.3:443
tcp  10.39.8.3:5092        10.10.50.101:59888    192.168.0.232:7680    192.168.0.232:7680
tcp  10.39.8.3:5166        10.10.50.101:59843    45.57.35.151:443      45.57.35.151:443
tcp  10.39.8.3:5157        10.10.50.101:59834    45.57.90.1:443        45.57.90.1:443
tcp  10.39.8.3:5098        10.10.50.101:59764    23.217.118.139:443    23.217.118.139:443
udp  10.39.8.3:5069        10.10.50.101:55175    172.64.41.3:443       172.64.41.3:443
tcp  10.39.8.3:5103        10.10.50.101:59769    23.217.118.139:443    23.217.118.139:443
tcp  10.39.8.3:5154        10.10.50.101:59831    45.57.90.1:443        45.57.90.1:443


```

## #########################################################
### Final NIC Addresses for the nodes (For Internet update):
```shell
10.10.50.1      ISR gateway

10.10.50.101    ai-node1
10.10.50.102    ai-node2
10.10.50.103    ai-node3
10.10.50.104    ai-node4
10.10.50.105    ai-node5
10.10.50.106    ai-node6
10.10.50.107    ai-node7
10.10.50.108    ai-node8

```

## ##################################################################
### Cisco Nexus 3172PQ Configuration for NIC: Mellanox COnnectx-3 VPI 
### MTU must be changed from 1500 to 9000
```shell
####################################################
### Original switch configuration & debugg terminal:
####################################################
cisconexus# showip brief
                ^
% Invalid command at '^' marker.
cisconexus# show interface brief

--------------------------------------------------------------------------------
Port   VRF          Status IP Address                              Speed    MTU
--------------------------------------------------------------------------------
mgmt0  --           up     192.168.0.143                           1000     1500

--------------------------------------------------------------------------------
Ethernet      VLAN    Type Mode   Status  Reason                   Speed     Por
t
Interface                                                                    Ch 
#
--------------------------------------------------------------------------------
Eth1/1        10      eth  access down    XCVR not inserted           10G(D) --
Eth1/2        1       eth  access down    XCVR not inserted           10G(D) --
Eth1/3        1       eth  access down    XCVR not inserted           10G(D) --
Eth1/4        1       eth  access down    XCVR not inserted           10G(D) --
Eth1/5        1       eth  access down    XCVR not inserted           10G(D) --
Eth1/6        1       eth  access down    XCVR not inserted           10G(D) --
Eth1/7        1       eth  access down    XCVR not inserted           10G(D) --
Eth1/8        1       eth  access down    XCVR not inserted           10G(D) --
Eth1/9        1       eth  access down    XCVR not inserted           10G(D) --
Eth1/10       1       eth  access down    XCVR not inserted           10G(D) --
Eth1/11       10      eth  access down    XCVR not inserted           10G(D) --
Eth1/12       10      eth  access down    XCVR not inserted           10G(D) --
Eth1/13       10      eth  access down    XCVR not inserted           10G(D) --
Eth1/14       10      eth  access down    XCVR not inserted           10G(D) --
Eth1/15       10      eth  access down    XCVR not inserted           10G(D) --
Eth1/16       10      eth  access down    XCVR not inserted           10G(D) --
Eth1/17       10      eth  access down    XCVR not inserted           10G(D) --
Eth1/18       10      eth  access down    XCVR not inserted           10G(D) --
Eth1/19       10      eth  access down    XCVR not inserted           10G(D) --
Eth1/20       20      eth  access down    XCVR not inserted           10G(D) --
Eth1/21       20      eth  access down    XCVR not inserted           10G(D) --
Eth1/22       20      eth  access down    XCVR not inserted           10G(D) --
Eth1/23       20      eth  access down    XCVR not inserted           10G(D) --
Eth1/24       20      eth  access down    XCVR not inserted           10G(D) --
Eth1/25       20      eth  access down    XCVR not inserted           10G(D) --
Eth1/26       20      eth  access down    XCVR not inserted           10G(D) --
Eth1/27       20      eth  access down    XCVR not inserted           10G(D) --
Eth1/28       20      eth  access down    XCVR not inserted           10G(D) --
Eth1/29       20      eth  access down    XCVR not inserted           10G(D) --
Eth1/30       30      eth  access down    XCVR not inserted           10G(D) --
Eth1/31       30      eth  access down    XCVR not inserted           10G(D) --
Eth1/32       30      eth  access down    XCVR not inserted           10G(D) --
Eth1/33       30      eth  access down    XCVR not inserted           10G(D) --
Eth1/34       30      eth  access down    XCVR not inserted           10G(D) --
Eth1/35       30      eth  access down    XCVR not inserted           10G(D) --
Eth1/36       30      eth  access down    XCVR not inserted           10G(D) --
Eth1/37       30      eth  access down    XCVR not inserted           10G(D) --
Eth1/38       30      eth  access down    XCVR not inserted           10G(D) --
Eth1/39       30      eth  access down    XCVR not inserted           10G(D) --
Eth1/40       1       eth  access down    XCVR not inserted           10G(D) --
Eth1/41       1       eth  access down    XCVR not inserted           10G(D) --
Eth1/42       1       eth  access down    XCVR not inserted           10G(D) --
Eth1/43       1       eth  access down    XCVR not inserted           10G(D) --
Eth1/44       1       eth  access down    XCVR not inserted           10G(D) --
Eth1/45       1       eth  access down    XCVR not inserted           10G(D) --
Eth1/46       1       eth  access down    XCVR not inserted           10G(D) --
Eth1/47       1       eth  access down    XCVR not inserted           10G(D) --
Eth1/48       1       eth  trunk  down    Link not connected         1000(D) --
Eth1/49       1       eth  access down    XCVR not inserted           40G(D) --
Eth1/50       1       eth  access down    XCVR not inserted           40G(D) --
Eth1/51       40      eth  access down    XCVR not inserted           40G(D) --
Eth1/52       40      eth  access down    XCVR not inserted           40G(D) --
Eth1/53       40      eth  access down    XCVR not inserted           40G(D) --
Eth1/54       40      eth  access down    XCVR not inserted           40G(D) --





cisconexus# 
cisconexus# 
cisconexus# 
cisconexus# 
cisconexus# 
cisconexus# 
-------------------------------------------------------------
cisconexus# show running-config interface ethernet 1/48

!Command: show running-config interface Ethernet1/48
!Time: Sat Oct  3 10:10:28 2026

version 7.0(3)I4(5)

interface Ethernet1/48
  switchport mode trunk
  speed 1000
  duplex full

cisconexus# 
*** Port Eth1/48 use to be connected to the Router at 1Gbps internet speed ***
--------------------------------------------------------------
cisconexus# configure terminal
rface mgEnter configuration commands, one per line. End with CNTL/Z.
mt0
  ip address 10.39.8.4/24
  no shutdown
exit

vrf context management
  ip route 0.0.0.0/0 10.39.8.1
exit

cisconexus(config)# 
cisconexus(config)# interface mgmt0
cisconexus(config-if)#   ip address 10.39.8.4/24
cisconexus(config-if)#   no shutdown
cisconexus(config-if)# exit
cisconexus(config)# 
cisconexus(config)# vrf context management
cisconexus(config-vrf)#   ip route 0.0.0.0/0 10.39.8.1
cisconexus(config-vrf)# exit
cisconexus(config)# 
cisconexus(config)# end
cisconexus# 

cisconexus# configure terminal
rface mgEnter configuration commands, one per line. End with CNTL/Z.
mt0
  ip address 10.39.8.4/24
  no shutdown
exit

vrf context management
  ip route 0.0.0.0/0 10.39.8.1
exit

cisconexus(config)# 
cisconexus(config)# interface mgmt0
cisconexus(config-if)#   ip address 10.39.8.4/24
cisconexus(config-if)#   no shutdown
cisconexus(config-if)# exit
cisconexus(config)# 
cisconexus(config)# vrf context management
cisconexus(config-vrf)#   ip route 0.0.0.0/0 10.39.8.1
cisconexus(config-vrf)# exit
cisconexus(config)# 
cisconexus(config)# end
cisconexus# 
cisconexus# 
cisconexus# 
cisconexus# copy running-config startup-config
[########################################] 100%
Copy complete, now saving to disk (please wait)...
cisconexus# 
cisconexus# 
cisconexus# 
cisconexus# show running-config interface mgmt0

!Command: show running-config interface mgmt0
!Time: Sat Oct  3 11:01:27 2026

version 7.0(3)I4(5)

interface mgmt0
  vrf member management
  ip address 10.39.8.4/24

cisconexus# show ip interface brief vrf management
IP Interface Status for VRF "management"(2)
Interface            IP Address      Interface Status
mgmt0                10.39.8.4       protocol-up/link-up/admin-up       
cisconexus# 
cisconexus# 
cisconexus# ping 10.39.8.1 vrf management
PING 10.39.8.1 (10.39.8.1): 56 data bytes
64 bytes from 10.39.8.1: icmp_seq=0 ttl=63 time=22.825 ms
64 bytes from 10.39.8.1: icmp_seq=1 ttl=63 time=0.689 ms
64 bytes from 10.39.8.1: icmp_seq=2 ttl=63 time=0.617 ms
64 bytes from 10.39.8.1: icmp_seq=3 ttl=63 time=0.617 ms
64 bytes from 10.39.8.1: icmp_seq=4 ttl=63 time=0.609 ms

--- 10.39.8.1 ping statistics ---
5 packets transmitted, 5 packets received, 0.00% packet loss
round-trip min/avg/max = 0.609/5.071/22.825 ms
cisconexus# 
cisconexus# ping 10.39.8.2 vrf management
PING 10.39.8.2 (10.39.8.2): 56 data bytes
36 bytes from 10.39.8.4: Destination Host Unreachable
Request 0 timed out
64 bytes from 10.39.8.2: icmp_seq=1 ttl=63 time=0.987 ms
64 bytes from 10.39.8.2: icmp_seq=2 ttl=63 time=1.135 ms
64 bytes from 10.39.8.2: icmp_seq=3 ttl=63 time=0.653 ms
64 bytes from 10.39.8.2: icmp_seq=4 ttl=63 time=0.506 ms

--- 10.39.8.2 ping statistics ---
5 packets transmitted, 4 packets received, 20.00% packet loss
round-trip min/avg/max = 0.506/0.82/1.135 ms
cisconexus# 
cisconexus# 
cisconexus# ping 10.39.8.2 vrf management
PING 10.39.8.2 (10.39.8.2): 56 data bytes
64 bytes from 10.39.8.2: icmp_seq=0 ttl=63 time=0.827 ms
64 bytes from 10.39.8.2: icmp_seq=1 ttl=63 time=0.595 ms
64 bytes from 10.39.8.2: icmp_seq=2 ttl=63 time=0.516 ms
64 bytes from 10.39.8.2: icmp_seq=3 ttl=63 time=0.731 ms
64 bytes from 10.39.8.2: icmp_seq=4 ttl=63 time=0.656 ms

--- 10.39.8.2 ping statistics ---
5 packets transmitted, 5 packets received, 0.00% packet loss
round-trip min/avg/max = 0.516/0.665/0.827 ms
cisconexus# 
cisconexus# 
cisconexus# ping 10.39.8.3 vrf management
PING 10.39.8.3 (10.39.8.3): 56 data bytes
36 bytes from 10.39.8.4: Destination Host Unreachable
Request 0 timed out
64 bytes from 10.39.8.3: icmp_seq=1 ttl=254 time=0.986 ms
64 bytes from 10.39.8.3: icmp_seq=2 ttl=254 time=0.698 ms
64 bytes from 10.39.8.3: icmp_seq=3 ttl=254 time=0.678 ms
64 bytes from 10.39.8.3: icmp_seq=4 ttl=254 time=0.667 ms

--- 10.39.8.3 ping statistics ---
5 packets transmitted, 4 packets received, 20.00% packet loss
round-trip min/avg/max = 0.667/0.757/0.986 ms
cisconexus# 
cisconexus# 
cisconexus# ping 10.39.8.3 vrf management
PING 10.39.8.3 (10.39.8.3): 56 data bytes
64 bytes from 10.39.8.3: icmp_seq=0 ttl=254 time=0.901 ms
64 bytes from 10.39.8.3: icmp_seq=1 ttl=254 time=0.665 ms
64 bytes from 10.39.8.3: icmp_seq=2 ttl=254 time=0.589 ms
64 bytes from 10.39.8.3: icmp_seq=3 ttl=254 time=0.703 ms
64 bytes from 10.39.8.3: icmp_seq=4 ttl=254 time=0.672 ms

--- 10.39.8.3 ping statistics ---
5 packets transmitted, 5 packets received, 0.00% packet loss
round-trip min/avg/max = 0.589/0.706/0.901 ms
cisconexus# 
cisconexus# 
cisconexus# 
cisconexus# ping 8.8.8.8 vrf management
PING 8.8.8.8 (8.8.8.8): 56 data bytes
64 bytes from 8.8.8.8: icmp_seq=0 ttl=111 time=19.245 ms
64 bytes from 8.8.8.8: icmp_seq=1 ttl=111 time=18.458 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=111 time=18.271 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=111 time=18.538 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=111 time=16.824 ms

--- 8.8.8.8 ping statistics ---
5 packets transmitted, 5 packets received, 0.00% packet loss
round-trip min/avg/max = 16.824/18.267/19.245 ms
cisconexus# 




##########################
##########################
## CONFIGURATION:       ##
##########################
##########################
cisconexus# show version
Software
  BIOS: version 4.0.0
  NXOS: version 7.0(3)I4(5)
  BIOS compile time:  12/05/2016
  NXOS image file is: bootflash:///nxos.7.0.3.I4.5.bin
  NXOS compile time:  12/23/2016 16:00:00 [12/24/2016 00:37:34]


cisconexus# show running-config interface mgmt0
cisconexus# show vlan brief
cisconexus# show running-config | section policy-map

#1: Configure nexus management (vrf): All lines are one command
$ configure terminal

interface mgmt0
  ip address 10.39.8.4/24
  no shutdown
exit

vrf context management
  ip route 0.0.0.0/0 10.39.8.1
exit

end

#2: Save configuration:
$ copy running-config startup-config
# if it asks:
Destination filename [startup-config]?
# Press ENTER

#3: Check Configuration:
$ show running-config interface mgmt0
$ show ip interface brief vrf management #  should show: mgmt0    10.39.8.4    up    up
$ show ip route vrf management
$ ping 10.39.8.1 vrf management
$ ping 10.39.8.2 vrf management
$ ping 10.39.8.3 vrf management
$ ping 8.8.8.8 vrf management

#4: Create ROCE Vlan (VLAN100):
$ configure terminal

vlan 100
  name ROCE
exit

end

#5: Check Vlan:
$ show vlan brief # Output: 100   ROCE   active

#6: Change VLAN 40 ports to VLAN 100: (NO GATEWAY ON VLAN 100)
# We deliberately do not create: $ interface vlan 100
# with an IP address.
# The Nexus is going to switch this traffic at Layer 2.
$ configure terminal

interface ethernet 1/51-54
  switchport
  switchport mode access
  switchport access vlan 100
  no shutdown
exit

end  

#7: Configure the 40-GbE interfaces
# The 9216 MTU gives us room for jumbo Ethernet frames
$ configure terminal

interface ethernet 1/51-54
  speed 40000
  mtu 9216
  no shutdown
exit

end

#8: Enable PFC
# The actual RoCE-specific portion
# Using: priority-flow-control mode on
# Important: PFC isn't the same thing as simply "turning on RoCE"
# This distinction matters.
# The physical 40-GbE link can work perfectly without PFC.
# LLM01
# 10.100.0.11
#     |
#    40G
#     |
# Nexus
#     |
#    40G
#     |
# LLM02
# 10.100.0.12
$ configure terminal

interface ethernet 1/51-54
  priority-flow-control mode on
exit

end

# This will allow normal Ethernet/IP traffic.
# PFC is what we use to provide lossless behavior for the selected traffic class under congestion.
# Cisco describes PFC as providing no-drop behavior for the CoS defined by the active network QoS policy

#9: Verify:
$ show interface priority-flow-control
$ show interface brief

$ interface Ethernet1/51
    switchport mode access
    switchport access vlan 100
    speed 40000
    mtu 9216
    priority-flow-control mode on


$ show running-config interface ethernet 1/51

#10 Save Configuration:
$ copy running-config startup-config

#11 Verify full configuration:
$ show interface ethernet 1/51
$ show interface brief
$ show running-config all | include jumbomtu
$ show interface priority-flow-control




########################################################
## Configure the two ConnectX-3 interfaces in Linux   ##
## On LLM01, identify the ConnectX-3 interface:       ##
########################################################
```shell
$ ip -br link
$ ip -br addr

$ sudo ip link set enp5s0  up
$ sudo ip addr replace 10.100.0.11/24 dev enp5s0 

$ ip -br addr show enp5s0 ### If no address 10.100.0.11/24 is showing
$ sudo ip addr replace 10.100.0.11/24 dev enp5s0
$ sudo ip link set enp5s0 up
                 ### Outcome of the commands above ### 
ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ 
ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ ip -br addr
lo               UNKNOWN        127.0.0.1/8 ::1/128 
enp3s0           UP             10.39.8.81/24 fe80::3997:d596:d7a4:2d04/64 
wlo1             DOWN           
enp5s0           UP             
ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ sudo ip link set enp5s0  up
[sudo] password for ai_node1: 
ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ sudo ip addr replace 10.100.0.11/24 dev enp5s0
ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ ip -br addrlo               UNKNOWN        127.0.0.1/8 ::1/128 
enp3s0           UP             10.39.8.81/24 fe80::3997:d596:d7a4:2d04/64 
wlo1             DOWN           
enp5s0           UP             10.100.0.11/24 fe80::4137:3d8a:f3d0:980/64 
ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ ip -br linklo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP> 
enp3s0           UP             d8:43:ae:78:96:26 <BROADCAST,MULTICAST,UP,LOWER_UP> 
wlo1             DOWN           8c:e9:ee:1a:3d:62 <NO-CARRIER,BROADCAST,MULTICAST,UP> 
enp5s0           UP             e4:1d:2d:0a:3e:71 <BROADCAST,MULTICAST,UP,LOWER_UP> 
ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ 

ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ ip -br addr show enp5s0
enp5s0           UP             
ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ sudo ip addr replace 10.100.0.11/24 dev enp5s0
ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ ip -br addr show enp5s0enp5s0           UP             10.100.0.11/24 fe80::4137:3d8a:f3d0:980/64 
ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ ^C

### Do the same configuration on the other clusters with their actual interface name


$ sudo apt update
$ sudo apt install iperf3
$ sudo apt install ethtool
$ sudo ethtool ens6
$ sudo ethtool -i ens6

$ cat /sys/class/net/ens6/carrier
$ sudo lshw -class network


### Setting up the internet connection for the RealTek NIC to the ISR on VLAN50
#### --------- Commands are good but it was a mistake ------------- ##########
#### This is configured for VLAN50, The 40Gbs must be on VLAN 100.
$ nmcli device status

$ sudo nmcli connection modify "Wired connection 1" connection.interface-name enp5s0
### or rename the interface:
$ sudo nmcli connection add type ethernet ifname enp5s0 con-name ISR-VLAN50


$ sudo nmcli connection modify "Wired connection 1" connection.interface-name  enp5s0
$ sudo nmcli connection modify "Wired connection 1" ipv4.method manual ipv4.addresses 10.10.50.102/24 ipv4.gateway 10.10.50.1 ipv4.dns "8.8.8.8 1.1.1.1" ipv4.never-default no ipv6.method disabled
### or:
$ sudo nmcli connection modify ISR-VLAN50 \
  ipv4.method manual \
  ipv4.addresses 10.10.50.101/24 \
  ipv4.gateway "10.10.50.1" \
  ipv4.dns "8.8.8.8 1.1.1.1" \
  ipv4.never-default no \
  ipv6.method disabled



$ sudo nmcli connection up ISR-VLAN50
$ ping -c 4 -I 10.10.50.101 10.10.50.1
$ ping -c 4 -I 10.10.50.101 8.8.8.8

#####  - THE CORRECTION - 
##### (Mistake was: Used of VLAN50 for the ROCE Network)
$ sudo nmcli connection delete ISR-VLAN50 # Delete VLAN50 and replace it with VLAN100 | ROCE

$ sudo nmcli connection add type ethernet ifname enp5s0 con-name ROCE

$ sudo nmcli connection modify ROCE ipv4.method manual ipv4.addresses 10.100.0.11/24 ipv4.never-default yes ipv4.gateway "" ipv4.dns "" ipv6.method disabled

$ sudo nmcli connection up ROCE # Activate VLAN100 | ROCE

$ ping -c 10 -I enp5s0 10.100.0.12 # Verify

$ ip -br addr show enp5s0 # Verify
# OUTPUT:
# ai_node1@ai-node1:~/go/src/github.com/BillyLouis$ ip -br addr show enp5s0
# enp5s0           UP             10.100.0.11/24 

$ ip -4 route get 10.100.0.12
# OUTPUT: 10.100.0.12 dev enp5s0 src 10.100.0.11




--------------------------------------------------------------------
### The Design:
                         FRONT OF NEXUS
                  +-------------------------+
                  |                         |
                  | Eth1/51 ── 40G ── LLM01 |
                  | Eth1/52 ── 40G ── LLM02 |
                  | Eth1/53 ── 40G ── LLM03 |
                  | Eth1/54 ── 40G ── LLM04 |
                  |                         |
                  | Eth1/48 = existing      |
                  |            1G trunk      |
                  +-------------------------+

                         BACK OF NEXUS
                              |
                            mgmt0
                              |
                         Ethernet cable
                              |
                         Zyxel Port 4
                              |
                         10.39.8.0/24
                              |
                         ASUS / ISR


-------------------------------------------------------------------  

Nexus mgmt0
    |
    | Ethernet cable
    |
Zyxel Port 4
    |
    +---- 10.39.8.0/24
             |
             +-- ASUS 10.39.8.1
             |
             +-- Zyxel 10.39.8.2
             |
             +-- ISR 10.39.8.3
             |
             +-- Nexus 10.39.8.4

```

###
### FULL NETWORK PATH:
                         INTERNET
                            |
                       ASUS 10.39.8.1
                            |
                Zyxel GS1900 10.39.8.2
                       /        \
                      /          \
                   ISR            Nexus
                10.39.8.3      mgmt0
                                  |
                              10.39.8.4
                                  |
                           Management only


       NORMAL LLM NETWORK              ROCE NETWORK
       ==================              ============

            ISR                         Nexus 3172PQ
             |                         VLAN 100
          VLAN 50                         |
             |                    +--------+--------+
       10.10.50.0/24             |        |        |
             |                   |        |        |
          1 GbE                 40G      40G      40G      40G
             |                   |        |        |        |
       +-----+-----+            LLM01    LLM02    LLM03    LLM04
       |     |     |             .11      .12      .13      .14
      LLM01 LLM02 LLM03
      .101  .102  .103


*** The NORMAL LLM NETWORK is not DHCP, device needs to be added (static configuration on PC/Machine) ***  




## ######################################################################
### THE COMPLETE NETWORK:
```shell
                         INTERNET
                            │
                      COX / ASUS
                      10.39.8.1
                            │
                     ┌──────┴──────┐
                     │   ZYXEL     │
                     │  GS1900     |
                     |  10.39.8.2  │
                     └──┬───────┬──┘
                        │       │
                       ISR    Nexus
                    10.39.8.3  mgmt0
                        │       10.39.8.4
                        │
                    VLAN 50
                  10.10.50.0/24
                        │
                 ┌──────┼──────┐
                 │      │      │
               LLM01  LLM02  LLM03 ...
              .101   .102   .103


                       NEXUS
                         │
                  ┌──────┼──────┐
                  │      │      │
                Eth51  Eth52  Eth53  Eth54
                  │      │      │      │
                 40G    40G    40G    40G
                  │      │      │      │
                LLM01  LLM02  LLM03  LLM04
                CX-3   CX-3   CX-3   CX-3
                 .11    .12    .13    .14
                  └──────┴──────┴──────┘
                         VLAN 100
                      10.100.0.0/24
                         ROCE ONLY


```



## Authors
- [Billy Louis](): ROCE - Local Large Language Model Cluster.


## Badges
Hardware Team: [EULA.com](https://www.icertis.com/contracting-basics/the-importance-of-the-end-user-license-agreement/)

[![EULA License](https://img.shields.io/badge/License-EULA-red.svg)](https://choosealicense.com/licenses/eula/)
