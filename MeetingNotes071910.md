
 The TLC met by teleconference on July 19, 2010 at 1:30 PM EST. 

## Agenda

 1. Bug squashing party?
 1. IMPACT nomination help
 1. Elections
 1. New submissions page
 1. New buildtools and new stables
 1. Buildtools progress
   * Projects converted so far
   * CoinAll 1.5
   * Changes to ADDLIBS, etc.
   * Should we put up some documentation?
   * Plan for converting the rest of the projects (help!)
 1. What direction to go in for installers?
 1. Next meeting


## Notes
 
 1. It was discussed and decided not to have a bug squashing party this year. 
 1. COIN-OR is being submitted for the INFORMS IMPACT prize and Mike Trick needs help with fodder 
 1. The call for nominations will go out soon. Some possible names were raised and will be contacted to see if there is interest.
 1. Leo Lopes has put up a new submissions page. Everyone should review it if they can.
 1. The interim stables (with reformatting, but no new build tools stuff) are out and have release versions.
 1. We are still sorting out the buildtools stuff. At the moment, the biggest issue is how to construct the variables related to library dependencies. It was noted that some of the dependencies get added multiple times and it is not really possible to sort out separate dependencies for each separate binary, since they are all lumped together in the ADDLIBS variable. To convert the rest of the projects (such as OS), we'll need to put up some documentation. That process should be started soon.
 1. The installers discussion was tabled.
 1. The next meeting will be August 2.

