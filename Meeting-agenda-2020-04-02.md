- Time: [Thursday, 2 April 2020, 21:00 UTC](https://www.timeanddate.com/worldclock/fixedtime.html?msg=Merely+Useful+meeting&iso=20200402T21&p1=1440&ah=1)
- Location: https://aarhusuniversity.zoom.us/j/4456133935
- Moderator: Damien Irving
- Note taker: Damien Irving
- Attendees: Damien Irving, Luke Johnston, Charlotte Wickham 
- Apologies:

## Agenda

1. Overview of progress to date on sections of content:
    - [Novice R](https://github.com/merely-useful/merely-useful.github.io/issues?utf8=✓&q=is%3Aissue+is%3Aopen+-label%3A%22on+hold%22+-label%3A%22discussion%22+-label%3A%22proposal%22+label%3A%22Novice+R%22+): all on hold
    - [Novice Python](https://github.com/merely-useful/merely-useful.github.io/issues?utf8=✓&q=is%3Aissue+is%3Aopen+-label%3A%22on+hold%22+-label%3A%22discussion%22+-label%3A%22proposal%22+label%3A%22Novice+Python%22+): all on hold
    - [Intermediate](https://github.com/merely-useful/merely-useful.github.io/issues?utf8=✓&q=is%3Aissue+is%3Aopen+-label%3A%22on+hold%22+-label%3A%22discussion%22+-label%3A%22proposal%22+label%3A%22Intermediate%22+): current focus of our efforts, specifically the chapter assignments in the table below
3. Overview of progress to date on [other items](https://github.com/merely-useful/merely-useful.github.io/issues?utf8=✓&q=is%3Aissue+is%3Aopen+-label%3A%22on+hold%22+-label%3A%22discussion%22+-label%3A%22proposal%22+-label%3A%22Intermediate%22+-label%3A%22Novice+R%22+-label%3A%22Intermediate%22+-label%3A%22Novice+Python%22)
4. [Proposals](https://github.com/merely-useful/merely-useful.github.io/issues?q=is%3Aopen+is%3Aissue+label%3Aproposal)
5. [Discussion items](https://github.com/merely-useful/merely-useful.github.io/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+label%3Adiscussion+-label%3A%22on+hold%22+)

## Minutes


### Progress report on Zipf's Law updates

| Chapter | Title | File | Assignee | Progress |
| ---     | ---   | ---  | ---      | ---      |
| 1 | Introduction | `py-rse-index.Rmd` | @DamienIrving | DONE |  
| 2 | Basics of the unix shell | `py-rse/bash-basics.Rmd` | @SaraMati | DONE | 
| 3 | Going further with the unix shell  | `py-rse/bash-advanced.Rmd` | @SaraMati | DONE |
| 4 | Command line programs | `py-rse/py-scripting.Rmd` | @DamienIrving | DONE |
| 5 | Git at the command line | `py-rse/git-cmdline.Rmd` | @cwickham | DONE |
| 6 | Advanced Git | `py-rse/git-advanced.Rmd` | @DamienIrving | [IN PROGRESS](https://github.com/merely-useful/merely-useful.github.io/pull/349) |  
| 7 | Automating Analyses | `py-rse/automate.Rmd` | @joelostblom | DONE |
| 8 | Program configuration | `py-rse/configuration.Rmd` | @DamienIrving | DONE | 
| 9 | Error handling | `py-rse/errors.Rmd` | @joelostblom | [UNDER REVIEW](https://github.com/merely-useful/merely-useful.github.io/pull/343) |   
| 10 | Working in teams | `py-rse/teams.Rmd` | @k8hertweck | DONE |
| 11 | Code style, review and refactor | `py-rse/style.Rmd` | @gvwilson | ABOUT TO START |
| 12 | Project structure | `py-rse/project.Rmd` | @k8hertweck | [IN PROGRESS](https://github.com/merely-useful/merely-useful.github.io/pull/331)|
| 13 | Python packaging | `py-rse/package-py.Rmd` | @joelostblom | [UNDER REVIEW](https://github.com/merely-useful/merely-useful.github.io/pull/341) |  
| 14 | Correctness | `py-rse/correct.Rmd` | @lwjohnst86 | DONE |
| 15 | Continuous integration | `py-rse/ci.Rmd` | @lwjohnst86 | [UNDER REVIEW](https://github.com/merely-useful/merely-useful.github.io/pull/329) |     
| 16 | Publishing | `py-rse/publish.Rmd` | @DamienIrving | DONE |  


### Minute notes

* We've missed our end of March deadline for updating all the chapters with the Zipf's Law content, but edits on the outstanding chapters are either in progress or under review, so we should hopefully be done by next meeting
* One we've hit DONE on every chapter in the table above, we'll need a similar table listing all the minor features and fixes that each chapter needs to be checked for. This will include:
  * [Exercises](https://github.com/merely-useful/merely-useful.github.io/issues?q=is%3Aissue+is%3Aopen+label%3A%22exercise+review%22)
  * [Acknowledgements](https://github.com/merely-useful/merely-useful.github.io/issues/332)
  * [Figures](https://github.com/merely-useful/merely-useful.github.io/issues/328)
  * Key points
  * [Current status of the project directory structure and scripts](https://github.com/merely-useful/merely-useful.github.io/issues/310)
  * [Heading format/levels](https://github.com/merely-useful/merely-useful.github.io/issues/323)
  * [Tense](https://github.com/merely-useful/merely-useful.github.io/issues/202)
* Those people who aren't involved in the final tidy up of the intermediate Python volume can probably resume work on the novice Python (now that we've established what Python concepts are and are not covered in the intermediate volume) or intermediate R (now that we've established Zipf's Law as the intermediate data analysis problem to focus on) volumes.
  * ACTION: Damien to ask who is interested in working on novice Python or intermediate R, to get a sense of whether we possibly need to bring some more people into the project to help
* NEXT MEETING: Should be 1 hour earlier to account for the fact that daylight savings has now started in many places in the Northern Hemisphere.