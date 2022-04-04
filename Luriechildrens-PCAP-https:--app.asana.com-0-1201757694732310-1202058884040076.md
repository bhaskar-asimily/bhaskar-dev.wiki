
Packet Captures on specific OUIs at Lurie

@Bhaskar Katukam for Lurie, Can you capture pcaps on the following IPs/MACs: Only on these 3 devices in a pcap:

1. 10.254.131.212

Facility
Luriechildrens Edge 2 eno7

10.254.131.212


2.  ec:b1:d7:3b:84:6f
3. 84:a9:3e:60:15:a5
========================================================================
https://app.asana.com/0/1201757694732310/1202058884040076



2.  ec:b1:d7:3b:84:6f

Facility
Luriechildrens Edge 1 eno8


6710.eno8

6710.eno8


============================================================

3. 84:a9:3e:60:15:a5

Luriechildrens Edge 1 eno7

tshark -i eno7 -f "ether host 84:a9:3e:60:15:a5" -w /var/log/asimily/lurie-asimily-edge-1-eno7.pcap


Luriechildrens Edge 1 eno7

root@luriechildrens-asimily-edge-1:/var/log/asimily # screen -ls
There is a screen on:
        901.edge1-eno7  (04/04/2022 02:06:50 PM)        (Detached)
1 Socket in /run/screen/S-root.

