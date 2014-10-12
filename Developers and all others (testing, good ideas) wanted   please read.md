AEBL is a mobile media device.

That's what we use as our tag line, but AEBL is much, much more than that, not just as ideas, but in function, that many general users will never see or notice...  or care about.

As things develop in the idea phase and move to and through proof of concept, they will be added to some document and into the repository.  For now, this is what we have, are using, and can announce in planning, that we could use help on.

AEBL relies on a number of side projects that are already developed and on Github or sourceforge, including but not limited to:

https://github.com/krattai/noo-ebs
Nine One One - Emergency Broadcast Framework, a new method for two essential services, using current technology and focused on the future.
+ noo-ebs is incorporated into AEBL

http://zeroconf.sourceforge.net/
and/or
http://www.avahi.org/
A system which facilitates service discovery on a local network via the mDNS/DNS-SD protocol suite.
+ avahi / zeroconf is incorporated into AEBL

https://github.com/jabberd2/jabberd2
The next generation of the jabberd project. It has been rewritten from the ground up to be scalable, architecturally sound and to support the latest XMPP Extension Protocols coming out of the XSF.
+ the jabberd2's XMPP messaging transport framework is being incorporated into AEBL.

https://github.com/cjdelisle/cjdns
A framework for a minimal configuration requirement network transport system for transmitting data in a ubiquitous and persistent manner.
+ the cjdns ubiquitous network packet transport is being incorporated into AEBL.

http://raspctl.com/
A web interface used on the AEBL.  Actually (current) repository here: https://bitbucket.org/inedit00/raspctl
+ the raspCTL web interface is the starting point for the AEBL web interface

https://github.com/dps/piui
A smart phone interface to the AEBL.
+ the piUI smart phone controller is the starting point for the AEBL smart phone controller interface

https://github.com/krattai/monoflow
A monolithic flow based programming system.
+ monoflow is the underlying programming framework for AEBL and will be utilized for add-ons

Certain tools as listed above may be merged into the AEBL project, but becoming familiar with them on their own project pages can be quite valuable.  Why would these projects be merged, rather than incorporating them into an AEBL build?  The primary reason is speed / efficiency.  Because of the nature of AEBL, the goal is to have everything as fast and effective as possible.  Many of the projects which are the basis of much of AEBL, have many more features than are necessary and that adds far more bloat to AEBL, than is desired.  So the core, desired features of these projects are pared down for use on AEBL, and by doing so, it is unlikely, and perhaps undesirable for any patches to be pushed back to those projects.

The core languages used for AEBL are C and Go lang ( http://golang.org/ ).  While much of AEBL is currently bash scripted, this does not lend itself well for cross platform integration, whereas C and Go will enable that future path.  Many of the projects above are C based and that was partly a condition of their incorporation and use in AEBL, although capabilities and efficiency were the primary reason.  Certain projects, and therefore code, is in other languages including perl, python, ruby and javascript.  As much and where possible, the code will be converted to C and/or Go to keep the code base consistent.

AEBL is being developed with the developer in mind.  We want to be sure that developers can provide needed and useful add ons and tools for the control and function of AEBL, including helper apps and blade like packages.

AEBL uses a (modified) [rolling release](http://en.wikipedia.org/wiki/Rolling_release) publishing method.  Modified in the sense that AEBL does use a version system, but versions are a lock step in the development cycle for new installs, but every installed system should upgrade through a patch and sync method.

It could be said that AEBL uses a modified [SCRUM](http://en.wikipedia.org/wiki/Scrum_%28software_development%29) development methodology, which incorporates aspects of SCRUM, as well as [RAD](http://en.wikipedia.org/wiki/Rapid_application_development), [XP](http://en.wikipedia.org/wiki/Extreme_programming), and [Prototyping](http://en.wikipedia.org/wiki/Software_prototyping) (in the testing / pre and to beta releases).  So I'll just call it the AEBL methodology.  What this means is, in conjunction with rolling releases, releases / patches are done on an ongoing basis, whether that be once a week, daily, or however necessary.  Collaboration will be self organizing, without a (daily, or ever) face-to-face requirement (as SCRUM requires), while collaboration will occur as often as necessary by what ever means. As with the XP, RAD and Prototype methodologies, it is strongly encouraged for quick prototyping and testing of new functions/features, using XP / RAD to get it production ready and into a patch / release as quickly as possible.  The idea of blades, or code and functions that do not effect other aspects of the system, at least not directly, favour these methods and also encourage the modular nature of AEBL of "pick and choose" functionality.

Of course, as mentioned above, we are not just looking for developers to help out.  We are looking for all aspects of technology professionals as well as business, design, marketing/pr, and even people with sciences background who can help with cross discipline interests (sensors, algorithms, etc.)

If you are interested in working on the AEBL project, please contact us at aeblmobile@gmail.com for more information.

Cheers!