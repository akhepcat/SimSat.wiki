Welcome to the SimSat wiki!


### I saw something like "netem qdisc 11: is non-work-conserving?"  in the dmesg.  Am I going to die?

Um, no.  It's because qdisc doesn't like packets being dropped in the netem before the packet scheduler. it's a silly error, and means nothing to us in this use case.

### Should I be concerned about the "RTNETLINK answers: Invalid argument" Error?

There are a few different places where this error could show up, and depending on where, it could be mostly cosmetic:

1. The error often occurs when the bridge port does not have a valid hardware address, such as during turn-up of the bridge.   

2. It can also be seen when there are differences in MTU size across physical interfaces, as by default it will use the smallest MTU size, and the error is generated when trying to adjust upward.  (We could work around the MTU issue by adding a 'dummy' interface with the MTU=9000 before adding physical interfaces... but we're lazy)

3. You may not have all the modules installed or available: you may need to install additional packages to support this. Maybe try 'yum install kernel-modules-extra' ...

### It's not working, and I can't see any eth* interfaces!

Congratulations. You're using a really new (~2016+) distribution that has chosen to abandon the legacy interface naming in favor of some other distribution-specific naming convention.  It's entirely possible to manually work around this by hacking at the script.  I just don't have access to all the distributions to do this.  But you can submit a patch!

### Is there a better write-up than the horrible README.md ?

Yes, actually, there is.  You can [read it here](http://projects.jason-rush.com/turn-an-old-pc-into-a-network-bandwidth-and-latency-simulator/).