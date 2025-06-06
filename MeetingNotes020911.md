
 The TLC will meet by teleconference on  February 9, 2011 at 4:00 PM EST. To join the teleconference:
 * USA Toll-Free: 888-426-6840
 * USA Caller Paid: 215-861-6239
 * For Other Countries, click [here](https://www.teleconference.att.com/servlet/glbAccess?process=1&accessCode=58875915&accessNumber=2158616239)
 * Participant Code: 58875915


# Agenda

New Business
 1. Update on pkg-config issues
 1. Updating documentation for new build tools functionality
 1. CoinAll 1.6 progress
 1. Visual studio support
 1. Hosting options see [this](https://projects.coin-or.org/CoinBoard/wiki/MeetingNotes20110214) and [this](https://projects.coin-or.org/CoinBoard/wiki/MeetingNotes20110131)
 1. SPAM problems
Old Business
 1. Revisiting the idea of not installing autoconf headers. 
 1. Mailing lists
 1. Installers
 1. Hudson status


# Notes

 1. It's been confirmed with the maintainer of pkg-config that there is no option to disable the automatic re-ordering of libraries, which has been causing some issues for us. For now, the biggest problems we're encountering with pkg-config, however, seem to be with the example on CYGWIN with cl. For now, we can just disable the use of pkg-config in those situations.
 1. There was a discussion of the need to update documentation for the build tools now that things are settling out a little. It seems that easiest way to do this is simply to make a clone of the Trac site, make the modifications on the cloned site, then replace the current site with the modified clone. We'll look into doing this.
 1. There has been minimal progress on CoinAll 1.6. A new SYMPHONY stable has been created, which uses the EPL. We are still waiting for Bonmin and Couenne to be converted to the new build system and a number of projects still need to be converted to the EPL.
 1. There was a discussion about support for Visual Studio 2005. It was agreed that the official policy will be not to support it going forward, but we may slip in a few fixes if they are provided to us by good samaritans.
 1. There was a short discussion of hosting options. It looks like Clemson will be the new host, but there is still the question of whether to buy support nor not and what kind of server to buy.
 1. There is still a problem with ticket SPAM. Matt will install a plug-in for moderating tickets that should solve the problem.

Respectfully submitted,

Ted Ralphs, TLC Chair