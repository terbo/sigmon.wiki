## Drone setup

Going to be testing $30 TP-Link mini routers with OpenWRT installed.
The considerations that went into this decision were this:

* Cheap
* Multiple compatible versions
* Should be powerful enough to simply capture and forward probe requests

So I'm thinking through deployment. Here is what I am planning:

* Server adds drones name, ap/psk, location (lat/long), hardware notes
* Drone boots, creates hidden wpa access point, waits for instructions.
* Server connects to drone AP & ssh - perhaps some sort of mesh could be used
* Server verifies drone system checksum, generates SSL key for REST onto ram disk
* Drone disables AP, connects to Server via REST, begins forwarding packets
* Drone also notifies Server of new Drone APs, and will activate an AP to provision

This is done because drones can be stolen; this way, the thief only has
a fairly generic router with no external storage, posing little security threat.
Once powered down any encryption keys are lost. I think Brendan O'Conner said,
'until they come with CO2 to freeze your machines ...' - this design is inspired
by him.

Additionally I may try and encrypt the OpenWRT installations; but this may not be worth
the trouble (think brick-city) especially since these devices are embedded; anyone
wanting to get onto them at this point probably has a JTAG in their back pocket anyway.

So all these devices should be running is a modified version of iwcap which will forward
packets over REST at 1 minute intervals; if a network connection is not available, it will
compress them onto the ram disk and send when connected.

Any programs on these drones will be either C or shell scripts, with a possibility of node if the port functions.

Server side will probably be MongoDB for its geographical features.

notes
SSID: i am drone and heres a key
AP: open AP AP-Challenge
SSID: connect AP psk Key+Challenge
Probe for Drone-Blue
AP opens: AP-Yellow
Connect: PSK Green


## Mongo DB

MongoDB ( 3.2.1 ) - ~224k probes, aggregates take .300ms.

<code>
{
	"ns" : "sigmon.clients",
	"count" : 428899,
	"size" : 54881448,
	"avgObjSize" : 127,
	"numExtents" : 9,
	"storageSize" : 68894720,
	"lastExtentSize" : 24391680,
	"paddingFactor" : 1,
	"paddingFactorNote" : "paddingFactor is unused and unmaintained in 3.0. It remains hard coded to 1.0 for compatibility only.",
	"userFlags" : 0,
	"capped" : false,
	"nindexes" : 1,
	"totalIndexSize" : 13931904,
	"indexSizes" : {
		"_id_" : 13931904
	},
	"ok" : 1
}
</code>
<br>
Because I want to slim down the requirements to the bare minimum, I'll be trying postgres next. Maybe mysql, probably not.<br>

Oh, and the below is totally invalidated, because I'm most likely going to use iwcap.<br>
<br>

## Python Wireless Captures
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

And memory usage after running for a bit: (pcapy also loaded logger)<br>
<br>
19559 root       37  17 59372 40208 13000 R 18.0  1.9 11:18.71 python wlansniff-scapy.py<br>
19570 root       37  17 59372 40208 13000 S  0.0  1.9  0:00.00 python wlansniff-scapy.py<br>
<br>
19560 root       37  17 19268 16200  8872 R 94.0  0.8 38:44.13 python wlansniff-tshark.py<br>
19569 root       37  17 88236 58088 33816 R 36.0  2.8 14:04.92 /usr/bin/tshark -l -n -T pdml -i mon0<br>
19579 root       37  17  7964  7136  6904 S  0.0  0.3  0:08.85 /usr/bin/dumpcap -n -i mon0 -Z none<br>
<br>
19635 root        3 -17 14336 11796  8348 S  2.0  0.6  1:45.31 python wlansniff-pcapy.py<br>
<br>
19662 root        3 -17 14744 12104  8236 S  2.0  0.6  1:50.48 python wlansniff-pcapy-log.py<br>