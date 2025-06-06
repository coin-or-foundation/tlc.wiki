# February 1, 2012

The TLC met by teleconference on February 1, 2012 at 4:00 PM EST.

# Agenda

Current Business
1. Special election
2. New CoinAll 1.6 release
   * Various minor fixes
   * Change to the build tools
3. Binaries and installers
   * Automated generation of binaries
   * Installers follow-up
   * RPM and .deb support
4. Move to new autotools version?
5. Jenkins status
6. Moderation system
7. Other priorities for coming year

Pending Business

1. Web site and mailing lists
2. Update of repository policy
3. Scrubbing of repository
   * Deactivate the RPX project?
   * Archiving of projects
   * "New" archived projects

# Notes

1. There will be a special election to fill the seat on the TLC vacated by Bill Hart. Suggestion for nominations are welcome. The call should go out soon. 
2. [CoinAll](CoinAll) 1.6 is nearing another release, following a round of releases of all included projects, in order to correct a few problems with the build system.
3. We are finally getting back to moving forward with binary distribution and installers. 
   1. Automated generation of binaries should be easy now with Jenkins and the TestTools project. John and Kipp are going to get an initial setup running.
   2. For installers, Ted is going to look again at InstallJammer. There is a question as to whether we should stick with it, given that the [InstallJammer](InstallJammer) project is no longer active. The goal is to be able to automatically generate both binaries and installers.
   3. Stefan is going to look into getting RPMs and .debs working again.
4. There was a discussion about whether to move to the new auto tools version or to possibly switch to something like CMake. Ted will firsst try to run the autotools with the most recent version of the autotools and see how badly it breaks. We'll then discuss the issue further at the next meeting.
5. There hasn't bee much movement on Jenkins. Kipp and John will try to move it forward.
6. Ted will make sure that the most recent version of the moderation TRAC plug-in is installed.

Respectfully submitted,

Ted Ralphs, TLC Chair