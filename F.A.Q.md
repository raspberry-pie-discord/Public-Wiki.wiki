Welcome to the Frequently Asked Questions page. This page has all the questions that we feel are asked and answered on a day to day basis.

Q: Can a Raspberry Pi run "x"
A: Maybe. There's not usually a firm yes or no answer for this question because every project done and every configuration will have a different load on the Pi. It depends on how light/optimized what ever you're trying to run is.

Q: Can I make a NAS with a Raspberry Pi
A: This is the question that we dread answering the most. Technically, yes; the real question is should you. The problem with making a NAS on the Pi 3s and lower was the terrible performance due to it only having a single USB 2.0 BUS for handling IO meaning the same controller used for your network is used for your drives which slows things down a ton. Now with the Pi 4 you get a USB 3.0 BUS which has incredible speed increases. You'll still see hindered performance and the biggest issue comes to data integrity and safety. SD cards are like paper and will burn out at any given moment with any sort of sudden power loss. Because of this there's a good chance that when you're writing data to the drives that the data will become corrupted. This is why most of us do not suggest it and suggest saving up for a proper NAS box.

Q: Can I stream video on a Raspberry Pi
A: Most likely you can. Now you're probably not going to get 4K60 content pumping out perfectly it depends on what Pi you are using, what platform you are streaming from, video bitrate, the resolution you are trying to stream at, and your allocated video memory.

Q: What Raspberry Pi should I get
A: Do you need something tiny that supports wifi and will remotely accept input or be used for insanely light work? Cool get the Pi 0W. Do you need something more powerful than a $50 smart phone? Then get the Pi 4.