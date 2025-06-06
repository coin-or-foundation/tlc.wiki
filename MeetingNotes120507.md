# TLC Meeting December 5, 2007

The TLC will meet by teleconference on December 5, 2007 at 1:30 PM EDT. To join the teleconference, call 877-421-0038 and use passcode 2646852 (COINTLC). 

## Agenda

1. Bcp release?

2. BuildTools issue

3. Binary release status update
   * Paring down the number of headers being included?
   * How about an installation directory for documentation/READMEs, etc.?
   * RPMs
   * CoinAll Update

4. Proposed TestTools project.

## Notes

1. Ted agreed to do the Bcp release for Bcp with Laci's permission.

2. It was agreed that the build tools should be modified so that header files get installed in include/coin, rather than in include/ to avoid creating a mess in the user's include/ root directory. Andreas will make the modifications after we get all PMs permission to make the appropriate changes for each project. ANdreas will also create a version of the buildtools that automatically installs minimal documentation in share/doc.

3. The [CoinAll](CoinAll) release will be done within a week. What remains is to get a release of BCP that uses the correct version of the build tools and do testing. 

4. There was a brief discussion of TestTools. It will be proposed as an official project in the near future.

Respectfully submitted,

Ted Ralphs, TLC Chair
