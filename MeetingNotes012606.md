# TLC Meeting January 26, 2006

The Technical Leadership council met by teleconference on 12/9/05. The meeting was called to order at 2:02 PM EST.

## Agenda

1. Committee Reports

   * Committee on stable releases and versioning (StableReleases).
   * Committee on distribution of binaries (BinaryDistribution).
   * Committee on moving the repository to subversion (MoveToSubversion).
   * Submissions manager
2. Old Business

3. New Business
 
   * Decision-making process
   * Project classification scheme
   * Build system
   * Is it a project?   
   * How to request changes?
   * Upgrades for cross-platform building
   * New subcommittee?
   * Other new business

## Notes

In Attendance:

* JP Fasano
* Leo Lopes
* Francois Margot
* Kipp Martin
* Ted Ralphs

### Committee Reports

1. The [committee on moving the repository to subversion](MoveToSubversion) has not met yet. They will have a reommendation in place by the next TLC meeting. There was no discussion.

2. The [committee on stable releases and versioning](StableReleases) has posted a [strawman proposal](StableReleases) for a versioning system. Their ultimate conclusion, however, was that it could not be finalized until the move to subversion occurs. This is because of the fact that how versioning is specifically handled will depend on the details of the subversion implementation. They are currently putting their work on hold until the move occurs. There was no discussion.

3. The [committee on distribution of binaries](BinaryDistribution) has posted a strawman proposal for a new project to distribute binaries. The details of the proposal were reviewed and members were generally in favor of the proposal. The next step will be to create a formal project, release the strawman for public comment and start putting together the first beta release. An issue closely related to that of binary distributions is upgrading the build environment, so that it supports cross-platform builds. A [page](CoinBuildSystem) has been created for comments on this issue.


### Old Business

None

### New Business

1. There was some discussion of what a formal project classification scheme should look like. It was generally agreed that there needs to be well-defined guidelines for determining a project's category, rather than the ill-defined scheme we currently have. A few ideas were mentioned, such as defining a production project to be one that meets the requirements for being in the binary distribution. A [ProjectCategories](ProjectCategories) page has been started to try to put together a formal proposal. One point that came up as an aside was that all grandfathered projects should be brought into compliance with current minimum guidelines as soon as possible.

2. There was some discussion of the [build system](CoinBuildSystem), but consensus was that it also has to wait for the move to subversion.

3. Disucssion of the decision-making process was tabled.

The next meeting will be February 16, 2006 at 2:00 PM EST ([MeetingNotes021606](MeetingNotes021606)). The meeting was adjourned at 3:10 PM.

Respectfully submitted,

Ted Ralphs
TLC Chair