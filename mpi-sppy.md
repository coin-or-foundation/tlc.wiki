# Contribution Review Checklist for Project mpi-sppy

## Next step

* Date of last action: 2026-10-14
* project announcement

## General

* Project Description: Python library for solving large scenario-based optimization problems under uncertainty on parallel hardware
* Contributor: David L. Woodruff
* Contact Date: 2026-10-01
* Handler: Stefan Vigerske
* Reviewer: Stefan Vigerske
* Sent instructions: no (2026-10-12)

## Legal

* Received [CSRO](https://www.coin-or.org/contributing/code/): yes (2026-10-13)
* Received [DOL](https://www.coin-or.org/contributing/code/): yes (2026-10-13)
* OSI-approved license: yes (BSD-3-Clause)

## Classification

* Classified (Level 1-5): 5

## Code and Documentation

* README/LICENSE files: exists and reasonable (2026-10-12)
* Project Roadmap ([Level 1 only](ProjectCategories)): n/a (2026-10-12)
* AUTHORS/INSTALL files (Level 2 and above): exists and reasonable (2026-10-12)
* Code builds (Level 2 and above): pip install in venv worked (2026-10-12)
* Documentation (Level 3 and above): https://mpi-sppy.readthedocs.io/en/latest/ (2026-10-12)
* Unit test (Level 4 and above): mpirun -n 2 mpi-sppy-one-sided-test passed (2026-10-12)
* Project binaries (Level 5): https://pypi.org/project/mpi-sppy/ (2026-10-12)

## Accepted

* Yes: (2026-10-13)

## Establishing Project

Submitter wrote:

> We ask to remain hosted at github.com/Pyomo/mpi-sppy as a
> remotely hosted COIN-OR project, since the development community and CI
> are established there.

* PM named: David L. Woodruff (UC Davis) (2026-10-12)
* PM familiar with [Guidelines and Procedures for Project Management](http://www.coin-or.org/management/forms/contribproc.pdf): no, why? (2026-10-14)
  * Legal issues
  * Tracking contributions
  * Responding to bugs
  * Using SVN
  * Using Trac
  * Setting up a static Web page
  * Standard practices (versioning and release, build procedures) 
* Parameters for project creation mailed to submission manager:

```
   # SVNPROJ  : the project's name in the SVN repository
   # PROJDESC : short project description
   # PM       : space separated list of project manager COIN-OR id's
   # PM_EMAIL : email address of the PM managing the mailing lists
```
* PM subscribed to mailing list: no mailing list (2026-10-14)
* Code imported: mirror setup at https://github.com/coin-or/mpi-sppy (2026-10-14)
* PM given write access: yes (2026-10-13)
* Trac page set up: no (2026-10-14)
* XML page (projDesc.xml, see documentation in the file itself, which can be copied and adapted from [here](https://projects.coin-or.org/svn/CoinWeb/trunk/projects/projDesc.xml)) set up: no (2026-10-14)
* Project listed on [projects list](http://www.coin-or.org/projects/), with link to XML file, should happen [automatically](https://projects.coin-or.org/CoinWeb/browser/trunk/projects/project_README): no (2026-10-14)

* Project announcement: requested PM to do this (2026-10-14)
* PM invited for full membership of COIN-OR (contact coin secretary): notified secretary (2026-10-14)

* Moved this page to [ArchivedChecklists](ArchivedChecklists): (2026-10-14)

