PyShark (0.3.6.1/TShark 1.12.1): 112kb code, requires wireshark..<br>
  Pros: Occasionally sees a client or two the others miss<br>
  Cons: Slower (uses CPU?)<br>
        Requires more memory (tshark & dumpcap in addition to python)<br>
<br>
Scapy (2.3.2.dev0): 3.5mb code<br>
  Pros: Largest install base, fastest packet resolution<br>
  Cons:<br>
Impacket (0.9.15.dev0): 5.1mb code<br>
  Pros: lowest memory footprint<br>
  Cons:<br>
<br>
Here is an example from 3 simple scripts to capture time, ssid, and signal strength:<br>
<br>
"wlansniff-scapy.py/dv8","1454196448.42","a0:02:dc:33:75:ee","-73","ASUS"<br>
"wlansniff-pcapy.py/dv8","1454196448.48","a0:02:dc:33:75:ee","-73","ASUS"<br>
"wlansniff-tshark.py/dv8","1454196448.89","a0:02:dc:33:75:ee","-73","ASUS"<br>
<br>
Scapy regularly delivers multiple packets before pcapy even responds,<br>
while tshark thinks about it.<br>
