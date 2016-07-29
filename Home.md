Welcome to the SimSat wiki!


* I saw something like "netem qdisc 11: is non-work-conserving?"  in the dmesg.  Am I going to die?

Um, no.  It's because qdisc doesn't like packets being dropped in the netem before the packet scheduler. it's a silly error, and means nothing to us in this use case.

* Should I be concerned about the "RTNETLINK answers: Invalid argument" Error?

It's mostly cosmetic for our use, but the error often occurs when the bridge port does not have a valid hardware address, such as during turn-up of the bridge.



* Is there a better write-up than the horrible README.md ?

Yes, actually, there is.  You can [read it here](http://projects.jason-rush.com/turn-an-old-pc-into-a-network-bandwidth-and-latency-simulator/).