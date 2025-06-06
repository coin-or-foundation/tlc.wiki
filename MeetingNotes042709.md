# April 27, 2009

The TLC will meet by teleconference on April 27, 2009 at 5:00 PM EST. To join the teleconference, call 877-421-0038 and use passcode 2646852 (COINTLC). 

# Agenda

1. CoinAll
2. Rethinking the build process (cont.)
3. New version of SVN (database conversion)
   * Completed last week.  New features enabled as a result listed [here](http://subversion.tigris.org/svn_1.5_releasenotes.html).
4. More problems with editing Wiki in Firefox
   * It is reported that these problems are solved in a newer version of Trac.  I (Matt) should be able to begin testing this week and deploy next week if there are no issues.
5. Splitting up CoinUtils

# Notes

1. There was a lengthy discussion about rethinking the build, led my Peter Malkin. His research so far indicates that using RPMs as the package management is perhaps the most portable. It seems as though there are installers for Linux, Mac OSX, and Windows/CYGWIN. To go this route, we would need to be careful about the library version numbering in order to allow multiple version of the same library to be installed, etc. Peter will continue to look into these issues.

2. The SVN repository database has been upgraded. Andreas reported no problems after extensive use. Kipp reported some problems that will be looked into.

3. The problems with editing the Wiki in Firefox were discussed briefly. Ted and Laci will debug this after the meeting. A planned upgrade of Trac may also potentially fix the problem. 

Respectfully submitted,

Ted Ralphs, TLC Chair
