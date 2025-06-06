# October 6, 2014

The TLC will meet by teleconference on October 6, 2014 at 2:00 PM EST. To join the meeting, see [FutureMeetings](FutureMeetings).

# Agenda

Current Business
 
1. Nominations for TLC
2. Working on new version of CoinAll.
2. Trying to get builds working on all platforms again ([jenkins.coin-or.org:8080]) 
1. Anyone want to work on new build tools version?
   * Tentatively keeping root directories
   * pkg-config-lite as a substitute for pkg-config?
   * Updates at [BuildTools ticket 95](https://projects.coin-or.org/BuildTools/ticket/95)
2. Project submissions update
   * Stefan is now submissions manager.
   * Git projects will have TRAC pages and SVN repos for now.
   * Lou is working on some clean-up of projects list.
3. Support for Git
   * Subgit is up and running
   * Compiled a list of current e-mails of all authors who contributed to CoinAll over all time (75!)
   * Several projects ported
   * More to come (do all of them?)
   * Github is a mirror only: not supporting pull requests for now 
   * Still not sure how to set up mirroring
   * Other technical issues (on hold for now)
   * Checking out code from git on COIN server (supported protocols, etc.)
   * In the long run, do we want to support monolithic checkouts?
   * Can/should we use subtrees? Or something else?
   * Hosting integration with github (Need to make a policy)
   * Making sure project information is available
   * Issue tracking, mailing lists, etc.
   * What goes in COIN-OR group? 
   * Only reviewed projects? Yes
   * Separate group for small projects (CoinBazaar)?
   * Will announce github group and support for git
4. Binaries, installers, packagers
   * Windows: Move to WiX?
   * EPM?
   * Debian and Fedora updates
   * AMPL builds: Should we join forces? Victor running for TLC.
5. Progress on !Homebrew/Linuxbrew/Winbrew
6. CMake harness 
   * [available](https://github.com/ycollet/coinor-cmake) for testing. 
   * AMPL also has a Cmake harness available
7. Coverity
   * Cbc is [there](https://scan8.coverity.com:8443/reports.htm#v10675/p10064) now
   * Should we add [new](https://scan.coverity.com/projects/new) ones?
8. Possible use of [figshare](http://figshare.com) to get DOIs for releases.
9. Problems with scripts: Anyone want to help?
   * [BuildTools](BuildTools) source doesn't get checked out properly (but not really a problem)
   * Need long-term fix for version number updates
   * Data projects don't get checked out into `pkgsource` directory.
   * Other issues?
10. Jenkins and TestTools

Pending Business

1. New [Web site](http://wptest.coin-or.org)
2. CMake
3. Moderation system
4. Web site and mailing lists
5. Update of repository policy
6. Scrubbing of repository
