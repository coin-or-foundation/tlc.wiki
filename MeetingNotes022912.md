# February 29, 2012

The TLC will meet by teleconference on February 29, 2012 at 4:00 PM EST. To join the teleconference, see [FutureMeetings](FutureMeetings).

# Agenda

Current Business
1. Special election
2. CoinAll 1.6.2 out
3. Binaries and installers
   * InstallJammer projects available for Linux and Windows 
   * Tested building installer from command-line
   * RPM and .deb support
4. Move to new autotools version
   * New branch created
   * Initial run looks promising
5. Jenkins and TestTools
   * More platforms?
   * Steps towards automated generation of binaries+installers

Pending Business

1. Moderation system
2. Web site and mailing lists
3. Update of repository policy
4. Scrubbing of repository

# Notes

1. There was another reminder of the special election.
2. CoinAll 1.6.2 fixes a few problems with MSVC++ and has been released.
2. There was an update on progress with InstallJammer
   * There are beta installers for Linux and Windows (just CYGWIN and MinGW for now).
   * Building an installer from the command line works fine, so we are making progress.
   * No progress on RPMs and .Debs
3. There was a discussion about movement on upgrading the auto tools.
   * A new branch has been created in the [BuildTools](BuildTools) to play with changes.
   * The initial run with the very latest version looks promising. It runs all the way through without errors, but then gives some erros when doing the actual configuration.
4. Progress is being made on Jenkins and TestTools. We'll discuss more next time.

Respectfully submitted,

Ted Ralphs, TLC Chair