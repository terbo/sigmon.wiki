Welcome to the sigmon wiki!

# Developing a tracking application
This idea started with my fascination with wireless security.
Then I noticed that others had done incredible amounts of work
in this area; mainly the [snoopy](http://github.com/sensepost/snoopy-ng) and [creepydol](http://blog.ussjoin.com/2013/08/creepydol.html) architectures.

Understanding of these tracking technologies is slowly hitting the masses.
While there are other ways to track and monitor individuals, this is one
method which you can opt-out of.

## Probe Amplification
Receive a probe, send a probe? Perhaps, but this probe amplification attack
will make it appear that everyone in range is searching for everyone elses
networks.

Not having ever used any of these commercial wireless tracking platforms, I
don't know how it would actually effect their data, however, on my system
which simply listens for probes with macs, ssids, and signal strengths,
my data is completely fuzzed.

Other patterns may be present in this data; [passive](https://www.usenix.org/legacy/event/sec06/tech/full_papers/franklin/franklin.pdf) [pdf] monitoring may be in use.

Other approaches to controlling this avenue of tracking have been addressed
by the IOS developers; but it doesn't seem to work as advertised. I won't be
updating past IOS 8.0.2 for the need to jailbreak, though.

Also a patch for wpa_supplicant may be possible.