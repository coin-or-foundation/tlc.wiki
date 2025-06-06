# TLC Meeting February 27, 2008

The TLC met by teleconference on February 27, 2008 at 1:30 PM EST. 

## Agenda

1. New submissions update
2. Cross-compilation issues
3. Cascade of releases
4. SLB update

## Notes

1. There was a general discussion of the status of new submissions. The main topic of conversation was a submission by Bill Hart, who is asking for a brief opinion as to the appropriateness of a submission he is considering making to COIN. Before he goes through the paperwork, he wanted to discuss whether this type of project makes sense. The reason is that it is a Python code project, which has some different features:
   * The Python code is not compiled
   * End-users will not generally check out the Python source tree, but instead they will use a Python-generated install script
   * The Python code project can generate multiple end-user applications
   * This last point is what makes me wonder if we should include this code in coin-or. The code project includes two end-user applications:
    * Pyomo: an abstract modeling tool for integer programs (with AMPL-like capabilities)
    * EXACT: a toolkit for specifying compilations experiments
 The Python code for these applications is somewhat intertwined, so it makes sense to manage these as one code project. However, the Pyomo application is clearly more relevant to coin-or. Should this code be included in coin-or?  Would it make sense to only include the Pyomo application releases, but then manage the Python code-base separately? (This is would allow coin-or users to employ this capability, but it would divorce the coin-or group from managing this software.) The general consensus was that Pyomo definitely looks good, EXACT overlaps with nightly build, perhaps the two could be merged if that makes sense. But EXACT may be useful on its own, too. It seems worth pursuing this submission.
1. Recently, a user complained that he was not able to use our autoconf set-up for cross-compilation. Andreas has followed up on this and will report back.
2. All pieces are in place to begin the cascade of releases leading to a release of [CoinAll](CoinAll). We will start this process rolling as soon as possible.
3. The COIN-OR Foundation is applying for [Google Summer of Code](https://projects.coin-or.org/Events/wiki/GoogleSummerOfCode2008). Anyone who is interested in being involved or has ideas for a project should contact Robin.

Respectfully submitted,

Ted Ralphs, TLC Chair


