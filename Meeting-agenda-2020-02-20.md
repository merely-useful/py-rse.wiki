- Time: [Thursday, 20 February 2020, 21:00 UTC](https://www.timeanddate.com/worldclock/fixedtime.html?msg=Merely+Useful+meeting&iso=20200220T21&p1=1440&ah=1)
- Location: https://zoom.us/j/8911989380
- Moderator: Kate Hertweck
- Note taker:
- Attendees: 
- Apologies:

## Agenda

1. Overview of progress to date on sections of content:
    - [Novice R](https://github.com/merely-useful/merely-useful.github.io/issues?utf8=✓&q=is%3Aissue+is%3Aopen+-label%3A%22on+hold%22+-label%3A%22discussion%22+-label%3A%22proposal%22+label%3A%22Novice+R%22+): all on hold
    - [Novice Python](https://github.com/merely-useful/merely-useful.github.io/issues?utf8=✓&q=is%3Aissue+is%3Aopen+-label%3A%22on+hold%22+-label%3A%22discussion%22+-label%3A%22proposal%22+label%3A%22Novice+Python%22+): all on hold
    - [Intermediate](https://github.com/merely-useful/merely-useful.github.io/issues?utf8=✓&q=is%3Aissue+is%3Aopen+-label%3A%22on+hold%22+-label%3A%22discussion%22+-label%3A%22proposal%22+label%3A%22Intermediate%22+): current focus of our efforts, specifically these [chapter assignments](https://github.com/merely-useful/merely-useful.github.io/issues/240#issuecomment-571508049)
3. Overview of progress to date on [other items](https://github.com/merely-useful/merely-useful.github.io/issues?utf8=✓&q=is%3Aissue+is%3Aopen+-label%3A%22on+hold%22+-label%3A%22discussion%22+-label%3A%22proposal%22+-label%3A%22Intermediate%22+-label%3A%22Novice+R%22+-label%3A%22Intermediate%22+-label%3A%22Novice+Python%22)
4. [Proposals](https://github.com/merely-useful/merely-useful.github.io/issues?q=is%3Aopen+is%3Aissue+label%3Aproposal)
    - [Exercises and narrative purpose](https://github.com/merely-useful/merely-useful.github.io/issues/319)
    - [Section headers](https://github.com/merely-useful/merely-useful.github.io/issues/323)
5. [Discussion items](https://github.com/merely-useful/merely-useful.github.io/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+label%3Adiscussion+-label%3A%22on+hold%22+)
    - [Figures](https://github.com/merely-useful/merely-useful.github.io/issues/328)
    - Set deadline for first working draft? (using Milestone [1](https://github.com/merely-useful/merely-useful.github.io/milestone/1)
    
6. Next steps
    - Goals for next meeting
    - Minute taker for next meeting

## Minutes

### Progress report on Zipf's Law updates

| Chapter | Title | File | Assignee | Progress |
| ---     | ---   | ---  | ---      | ---      |
| 1 | Introduction | `py-rse-index.Rmd` | @DamienIrving | DONE |  
| 2 | Basics of the unix shell | `py-rse/bash-basics.Rmd` | @SaraMati | [DONE](https://github.com/merely-useful/merely-useful.github.io/pull/326) | 
| 3 | Going further with the unix shell  | `py-rse/bash-advanced.Rmd` | @SaraMati | [DONE](https://github.com/merely-useful/merely-useful.github.io/pull/326) |
| 4 | Command line programs | `py-rse/py-scripting.Rmd` | @DamienIrving | [UNDER REVIEW](https://github.com/merely-useful/merely-useful.github.io/pull/325) |
| 5 | Git at the command line | `py-rse/git-cmdline.Rmd` | @cwickham | [READY FOR REVIEW](https://github.com/merely-useful/merely-useful.github.io/pull/306) |
| 6 | Advanced Git | `py-rse/git-advanced.Rmd` | @SaraMati | |  
| 7 | Automating Analyses | `py-rse/automate.Rmd` | @joelostblom | [READY FOR REVIEW](https://github.com/merely-useful/merely-useful.github.io/pull/307) |
| 8 | Program configuration | `py-rse/configuration.Rmd` | @DamienIrving |  
| 9 | Error handling | `py-rse/errors.Rmd` | @joelostblom | |   
| 10 | Working in teams | `py-rse/teams.Rmd` | @k8hertweck | [IN PROGRESS](https://github.com/merely-useful/merely-useful.github.io/pull/327) | [IN PROGRESS](https://github.com/merely-useful/merely-useful.github.io/pull/327) |
| 11 | Code style, review and refactor | `py-rse/style.Rmd` | @gvwilson |  
| 12 | Project structure | `py-rse/project.Rmd` | @k8hertweck | |
| 13 | Python packaging | `py-rse/package-py.Rmd` | @joelostblom | |  
| 14 | Correctness | `py-rse/correct.Rmd` | @lwjohnst86 | [IN PROGRESS](https://github.com/merely-useful/merely-useful.github.io/pull/317) |
| 15 | Continuous integration | `py-rse/ci.Rmd` | @lwjohnst86 | [IN PROGRESS](https://github.com/merely-useful/merely-useful.github.io/pull/329) |     
| 16 | Publishing | `py-rse/publish.Rmd` | @DamienIrving | |  

### Notes

Present:
-   Charlotte W.
-   Damien I.
-   Greg W.
-   Joel O.
-   Kate H.
-   Luke J.
-   Sara M.

-   Issue #319 (aligning exercises and narratives): resolved enough; closed.
-   Issue #323 (rewriting headers) resolved; closed.
-   Issue #328 (figures):
    -   "Does anyone really geek out on making diagrams?" much head-shaking.
    -   "Should the person doing the chapter do the rough?"
        -   Greg W.: include rough screenshots and photos of hand-drawn diagrams.
        -   Use `git blame` to find the person who asked for the figure.
-   Kate H.: should we have a checklist (yet) for chapter-complete?
    -   Not yet.
-   Kate H.: should we include concept maps in each chapter?
    -   No one is strongly in favor of diagrammatic, so do point-form.
-   Persistent LaTeX error :-/