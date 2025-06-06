# May 29, 2008

The TLC will meet by teleconference on May 29, 2008 at 8:00 PM ET. To join the teleconference, call 877-421-0038 and use passcode 2646852 (COINTLC). 

## Agenda

1. CoinAll release
2. Porting to gcc 4.3
3. Upgrade version of autotools 
   * Treat as third party
   * Consistency with cppad
   * pkg-config
4. Support for MSVC++ 9
5. Bug-squashing party 2008
6. Treatment of dependencies
7. Version info proposal
8. Cross-compilation issues with mingw32msvc
9. OsiGlpk
 
## Notes

1. Due to the continuously mounting mounting number of new updates and bug fixes to [CoinAll](CoinAll) projects, it was decided to just make release 1.1.0 now and to have a bug-fix release 1.1.1in about two weeks.
2. There was some discussion of issues arising when porting code to gcc 4.3. It seems that [CoinAll](CoinAll) will be able to compile with gcc 4.3 after some minor tweaking. 
3. It was agreed to try undertaking an upgrade of the autotools to a more recent version than the one we are currently using. There was some discussion of the possibility of also trying to use pkg-config. 
4. It was decided not to provide project files for MSVC++ 9 at this time, as the converter from version 8 seems to work very well and we don't want to support both sets.
5. The bug-squashing party has been tentatively scheduled for August 14-15.
6. The remainder of the agenda items were tabled.

Respectfully submitted,

Ted Ralphs, TLC Chair