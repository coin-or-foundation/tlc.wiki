
 The TLC met by teleconference on March 2, 2011 at 4:00 PM EST.


## Agenda

Current Business
 1. Updating documentation for new build tools functionality
 1. CoinAll 1.6 progress
   * Revisiting the idea of not installing autoconf headers. 
   * Look at how dependencies are handled.
 1. Visual studio support
 1. Hosting options see [this](https://projects.coin-or.org/CoinBoard/wiki/MeetingNotes20110214) and [this](https://projects.coin-or.org/CoinBoard/wiki/MeetingNotes20110131)
 1. SPAM problems
Pending Business
 1. Mailing lists
 1. Installers
 1. Hudson status


## Notes

 1. Stefan has updated the BuildTools documentation to reflect the state of version 0.7. The documentation for version 0.5 is now archived [here](https://projects.coin-or.org/BuildTools-0.5).
 1. There are still a number of things holding up progress CoinAll 1.6.
  * Releases of Ipopt, Couenne, and Bonmin need to be made.
  * Some projects still need to be converted to BuildTools 0.7 (!Bcp, etc).
  * Some project still need to be converted to EPL (CHiPPS). 
  * A few things still need to be done to complete changes to BuildTools.
    * Revisit with autoconf headers should be installed or not. 
    * Revisit the construction of the Dependencies file for releases (should it contain releases or not?).
 1. Lou has updated the documentation on Visual Studio on the MSVisualStudio [wiki](https://projects.coin-or.org/MSVisualStudio).
 1. The hosting question has largely been resolved in discussions on the SLB. COIN will move to being hosted at Clemson.
 1. The SPAM issue has also been resolved through the installation of a ticket moderation system.

Respectfully submitted, 

Ted Ralphs, TLC Chair 