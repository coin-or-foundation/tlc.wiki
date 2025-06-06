# June 22, 2009

The TLC will meet by teleconference on  June 22, 2009 at 5:00 PM EST. To join the teleconference, call 877-421-0038 and use passcode 2646852 (COINTLC). 

# Agenda

1. Bug Squashing Party Planning
2. CoinAll Status
3. Build process reform first steps
   * Change externals to releases whereever possible
   * Implement --with-proj-name functionality
   * Versioning of libraries, executables, and installation directories
   * Standard function to return version number (automatic generation?)
   * Check for source compatibility in ./configure
   * Script to check out the latest releases of externals
4. SVN upgrade
5. Cgl dependency on Clp
6. Splitting up CoinUtils

# Notes

1. It was decided to move the bug squashing party to July 7-8 in order to allow more time for planning. There is now a planning page [here](BugSquashingParty09). We will fix bug primarily in stable version and merge them into trunks afterwards. We may also test project trunks with externals pointing to releases if there is time.

2. At the moment, there are only a few projects still left to create releases before CoinAll 1.3 can finally be released. There was discussion about whether changing the externals of CoinAll at this late stage was a good idea.

3. There was more discussion about the build process. All agreed that the first step is changing externals of trunks and stables to point to releases. This will be announced to PMs prior to the BSP and (hopefully) implemented around the time of the BSP. Among the next steps will be to implement the --with-proj option so that a PM could optionally point to installed versions of the COIN binaries for dependent projects. Andreas says this will not be hard to implement, but he doesn't know when he'll have the time to implement it. A third step that can/should be undertaken fairly quickly is to implement naming of project libraries by version number. 

4. Laci will think about and post a plan to divide up CoinUtils.

Respectfully submitted,

Ted Ralphs, TLC Chair 