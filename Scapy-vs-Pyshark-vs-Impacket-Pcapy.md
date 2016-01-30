PyShark (0.3.6.1/TShark 1.12.1): 112kb code, requires wireshark..
  Pros: Occasionally sees a client or two the others miss
  Cons: Slower (uses CPU?)
        Requires more memory (tshark & dumpcap in addition to python)

Scapy (2.3.2.dev0): 3.5mb code
  Pros: Largest install base, fastest packet resolution
  Cons:
Impacket (0.9.15.dev0): 5.1mb code
  Pros: lowest memory footprint
  Cons:

Here is an example from 3 simple scripts to capture time, ssid, and signal strength:

"wlansniff-scapy.py/dv8","1454196448.42","a0:02:dc:33:75:ee","-73","ASUS"
"wlansniff-pcapy.py/dv8","1454196448.48","a0:02:dc:33:75:ee","-73","ASUS"
"wlansniff-tshark.py/dv8","1454196448.89","a0:02:dc:33:75:ee","-73","ASUS"

Scapy regularly delivers multiple packets before pcapy even responds,
while tshark thinks about it.
