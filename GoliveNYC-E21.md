EDGE_NUMS=21
ON_PREM_IP=34.127.23.12
MAIN_SERVER_IP=34.83.27.244
EDGE_IP=172.17.27.2
ON_PREM_PORT=5568
CAPTURE_INTERFACES=eno8,eno7
CAPTURE_IDS=0,1
RATE_LIMIT=100
NUM_THREADS=8
ZMQ_SOCKET_TYPE=1
ENCRYPT_OPTION=1
PARSE_AT_EDGE=1
DEBUG_REQUIRED=0
FILTER_OPTION=
SITE_NAME=nychealth
EDGE_CLIENT=1
CMD_CLIENT=1
CCS_HOST=ccs.asimily.com
HIGH_PRIORITY_PROCESSING=1
HIGH_PRIORITY_FILTER_OPTION='tcp[tcpflags]&(tcp-syn)==(tcp-syn)'
HIGH_PRIORITY_NUM_THREADS=4



Please Note:
Please post status on a PoC Edge or a existing site bring up on a poc/go-live channel must be in  in this format:
Is the management port connection working between Edge and Cloud server. YES 
Are we able to connect to the Edge box? YES
If we can connect to the edge, is there SPAN traffic received on the box? 
If Edge to Cloud connectivity is verified, is there SPAN traffic received on the Cloud server
Is there any other issue we see ? : eg: SPAN traffic is present and we can connect to the box but not all ports are open (eg port 22)
If link in not working mention which firewall ports are not open. Check and add all firewall ports in one message (e.g. Ubuntu, Sophos)
Are we not receiving SPAN traffic on all the configured SPAN ports on the edge


Settings for eno8:
        Supported ports: [ FIBRE ]
        Supported link modes:   10000baseT/Full
        Supported pause frame use: Symmetric
        Supports auto-negotiation: No
        Supported FEC modes: Not reported
        Advertised link modes:  10000baseT/Full
        Advertised pause frame use: Symmetric
        Advertised auto-negotiation: No
        Advertised FEC modes: Not reported
        Speed: 10000Mb/s
        Duplex: Full
        Port: FIBRE
        PHYAD: 0
        Transceiver: internal
        Auto-negotiation: off
        Supports Wake-on: d
        Wake-on: d
        Current message level: 0x00000007 (7)
                               drv probe link
        Link detected: yes
root@ac-cbk-kings-asimily-3-bldg-c-r:/ # ethtool eno7
Settings for eno7:
        Supported ports: [ FIBRE ]
        Supported link modes:   10000baseT/Full
        Supported pause frame use: Symmetric
        Supports auto-negotiation: No
        Supported FEC modes: Not reported
        Advertised link modes:  10000baseT/Full
        Advertised pause frame use: Symmetric
        Advertised auto-negotiation: No
        Advertised FEC modes: Not reported
        Speed: 10000Mb/s
        Duplex: Full
        Port: FIBRE
        PHYAD: 0
        Transceiver: internal
        Auto-negotiation: off
        Supports Wake-on: d
        Wake-on: d
        Current message level: 0x00000007 (7)
                               drv probe link
        Link detected: yes
root@ac-cbk-kings-asimily-3-bldg-c-r:/ #
