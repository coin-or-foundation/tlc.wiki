# TLC Meeting October 24, 2006

The TLC met by teleconference on October 24, 2006 at 1:00 PM EST. 

## Agenda

1. `Data` project. 

2. Status of script to release tarballs

3. Status of project Web pages

4. Binary distribution

5. Creation of an umbrella project for COIN (see [docrepo.pdf](https://projects.coin-or.org/CoinTLC/attachment/wiki/MeetingNotes091206/docrepo.pdf))

6. Dual licensing issues

## Notes

1. Currently, Clp, Cbc, Osi, and SYMPHONY use the `Data` project to do full unit testing. Requiring users to download the full Data project, even though they do not necessarily need to do full unit testing in order to verify installation is undesirable. It was decided that we should strongly encourage project managers to create a short **installation verification test** that would depend only on instances in the `Data/Sample` directory (more could be added if needed). A suggested paradigm for implementation would be to have two different make targets for testing: `make test` would do a short installation verification test and would only assume the existence of `Data/Sample`, while `make fulltest` would do a complete unit test and would assume the existeance of the full `Data` directory.

2. The scripts for producing tarballs have been created. Laci will modify them so that tarball generation can be supressed on a directory-by-directory basis by placing a `norelease.txt` file in any directory for which no tarball should be generated. Other directories will then continue to have automatic generation. It was also agreed that 
   * We will stop using the term **tarballs** since many people do not know what this term means and start using the word **archives**. 
   * We will rename the directory into which we place the archives www.coin-or.org/Download
   * We will start producing archives in both .zip and .tgz format.
 
3. Implementation of the changes required to allow users to post static Web pages is under way, but not yet complete.

4. Now that most projects have point releases, we will try again to generate binary distributions for the core projects. Initially, this will be done manually by volunteers who download the project, build them with default settings, archive the contents of the `bin/`, `lib/`, and `include/` directories, and manually upload them. The eventual goal would be to make this a fully automated process.

5. There was a discussion of what to do with the current BuildTools project (make it into a single umbrella project for all of COIN, separate it into several projects, etc), but nothing was decided.

6. Discussion of dual licensing issues was tabled until after INFORMS.

Respectfully submitted,

Ted Ralphs, TLC Chair
