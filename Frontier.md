
# Contribution Review Checklist for Frontier

Contributor wrote:
> I'd like to submit a new project for inclusion in the COIN-OR repository:
> Frontier (https://github.com/cafzal/frontier), an open-source engine that
> makes multi-objective optimization usable through AI agents.
>
> Frontier is a Python MCP (Model Context Protocol) server over a
> multi-objective core: model building, NSGA-II/III solves (via pymoo), and
> an exact audit layer that certifies heuristic frontiers against HiGHS (CPU)
> or NVIDIA cuOpt (GPU) on supported problem shapes, including solver-exact
> sensitivity from duals. It is an interface project in spirit: PuLP made
> solvers usable from Python; Frontier makes them usable by agents, so
> practitioners can model, solve, and interrogate tradeoffs in plain
> language. With cuOpt and HiGHS both now mirrored at COIN-OR, it would give
> the repository a front door for the agent workflows now arriving in
> optimization practice. I noticed the collection currently lists no
> multi-objective or agent-interface project.
> [...]
> Some of the thinking behind the project is written up here:
> https://camafzal.substack.com/p/making-optimization-accessible-ai

> On moving vs. mirroring: I'd prefer to keep the canonical repository in my
> own namespace and have COIN-OR mirror it, the way cuOpt and HiGHS are set
> up. I'll keep developing in github.com/cafzal/frontier and am glad to have
> it mirrored and listed under coin-or; happy to be added to the coin-or
> organization for that.

## Next step

* 2026-07-07: received CSRO and DOL
* what's next in the process: mirror project into coin-or space

## General

* Project Description: Optimization toolkit for AI agents and their users to navigate multi-objective decisions by exploring solutions and their tradeoffs across scenarios. Written in Python.
* Contributor: Cameron Afzal (https://github.com/cafzal)
* Contact Date: 2026-06-16
* Handler: Stefan Vigerske
* Reviewer: Stefan Vigerske
* Sent instructions: (date)

## Legal

* Received [CSRO](https://www.coin-or.org/contributing/code/): yes (2026-07-07)
* Received [DOL](https://www.coin-or.org/contributing/code/): yes (2026-07-07)
* OSI-approved license: Apache 2.0

## Classification

* Classified (Level 1-5): 4

## Code and Documentation

* README/LICENSE files: yes (2026-06-29)
* Project Roadmap ([Level 1 only](ProjectCategories)): n/a (2026-06-29)
* AUTHORS/INSTALL files (Level 2 and above): yes (2026-06-29)
* Code builds (Level 2 and above): CI job passed (2026-06-29)
* Documentation (Level 3 and above): in README (2026-06-29)
* Unit test (Level 4 and above): pytest's pass in CI (2026-06-29)
* Project binaries (Level 5): no (2026-06-29)

## Accepted

* Yes: 2026-07-08

## Establishing Project

* PM named: Cameron Afzal (2026-07-08)
* PM familiar with [Guidelines and Procedures for Project Management](http://www.coin-or.org/management/forms/contribproc.pdf): (2026-07-08)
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
* PM subscribed to mailing list: no mailing list (2026-07-08)
* Code imported: (date)
  * To move a project to the COIN-OR space at [GitHub](GitHub), first make the current owner a member of the COIN-OR organization (https://github.com/orgs/coin-or/people). Next, temporarily enable "Repository Creation" permissions at https://github.com/organizations/coin-or/settings/member_privileges
* PM given write access: (date)
* Trac page set up: (date)
* XML page (projDesc.xml, see documentation in the file itself, which can be copied and adapted from [here](https://projects.coin-or.org/svn/CoinWeb/trunk/projects/projDesc.xml)) set up: (date)
* Project listed on [projects list](http://www.coin-or.org/projects/), with link to XML file, should happen [automatically](https://projects.coin-or.org/CoinWeb/browser/trunk/projects/project_README): (date) 

* Project announcement: (date)
* PM invited for full membership of COIN-OR (contact coin secretary): (date)

* Moved this page to [ArchivedChecklists](ArchivedChecklists): (date)

