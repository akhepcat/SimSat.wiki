Welcome to the SimSat wiki!


* I saw something like "netem qdisc 11: is non-work-conserving?"  in the dmesg.  Am I going to die?

Um, no.  It's because qdisc doesn't like packets being dropped in the netem before the packet scheduler. it's a silly error, and means nothing to us in this use case.

