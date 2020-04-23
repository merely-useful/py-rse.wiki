- Time: [Thursday, 23 April 2020, 20:00 UTC](https://www.timeanddate.com/worldclock/fixedtime.html?msg=Merely+Useful+meeting&iso=20200423T20&p1=1440&ah=1)
- Location: https://zoom.us/j/6047493418
- Moderator: Damien Irving
- Note taker: Luke Johnston
- Attendees: Greg, Joel, Damien, Sara, Luke, Charlotte
- Apologies:

## Agenda

1. Python RSE

> Now that we've hit DONE on every chapter in the table below,
> we need to do a sweep of all the chapters to complete any 
> outstanding FIXME's and to ensure consistent formatting across chapters.
> This will include:
>   * [Exercises](https://github.com/merely-useful/merely-useful.github.io/issues?q=is%3Aissue+is%3Aopen+label%3A%22exercise+review%22)
>   * [Acknowledgements?](https://github.com/merely-useful/merely-useful.github.io/issues/332)
>   * [Figures?](https://github.com/merely-useful/merely-useful.github.io/issues/328) (How complete do they need to be at this stage?)
>   * Key points
>   * [Current status of the project directory structure and scripts?](https://github.com/merely-useful/merely-useful.github.io/issues/310) [#363](https://github.com/merely-useful/merely-useful.github.io/pull/363)
>   * [Heading format/levels?](https://github.com/merely-useful/merely-useful.github.io/issues/323)
>   * [First or second person?](https://github.com/merely-useful/merely-useful.github.io/issues/202)
>   * [Setup?](https://github.com/merely-useful/merely-useful.github.io/issues/305)
>   * Zipf's Law narrative consistency 
>   * [f-strings](https://github.com/merely-useful/merely-useful.github.io/issues/342)

> Each item with a question mark needs to be discussed at this meeting
> because we haven't settled on exactly what is required.

2. R RSE

3. Novice Python

## Progress report on Zipf's Law updates

| Chapter | Title | File | Assignee | Progress |
| ---     | ---   | ---  | ---      | ---      |
| 1 | Introduction | `py-rse-index.Rmd` | @DamienIrving | DONE |  
| 2 | Basics of the unix shell | `py-rse/bash-basics.Rmd` | @SaraMati | DONE | 
| 3 | Going further with the unix shell  | `py-rse/bash-advanced.Rmd` | @SaraMati | DONE |
| 4 | Command line programs | `py-rse/py-scripting.Rmd` | @DamienIrving | DONE |
| 5 | Git at the command line | `py-rse/git-cmdline.Rmd` | @cwickham | DONE |
| 6 | Advanced Git | `py-rse/git-advanced.Rmd` | @DamienIrving | [UNDER REVIEW](https://github.com/merely-useful/merely-useful.github.io/pull/349) |  
| 7 | Automating Analyses | `py-rse/automate.Rmd` | @joelostblom | DONE |
| 8 | Program configuration | `py-rse/configuration.Rmd` | @DamienIrving | DONE | 
| 9 | Error handling | `py-rse/errors.Rmd` | @joelostblom | DONE |   
| 10 | Working in teams | `py-rse/teams.Rmd` | @k8hertweck | DONE |
| 11 | Code style, review and refactor | `py-rse/style.Rmd` | @gvwilson | DONE |
| 12 | Project structure | `py-rse/project.Rmd` | @k8hertweck | [IN PROGRESS](https://github.com/merely-useful/merely-useful.github.io/pull/331)|
| 13 | Python packaging | `py-rse/package-py.Rmd` | @joelostblom | DONE |  
| 14 | Correctness | `py-rse/correct.Rmd` | @lwjohnst86 | DONE |
| 15 | Continuous integration | `py-rse/ci.Rmd` | @lwjohnst86 | DONE |     
| 16 | Publishing | `py-rse/publish.Rmd` | @DamienIrving | DONE |  


## Minutes

- Assign out exercises, add more to chapters.
- Move acknowledgements to one section, near beginning. Greg will take it.
- Deal with git history and change timestamps? Greg will look into it (#364)
- #363 PR: Add tree to end, start of chapters? For each chapter or no? 
    - Prefer end of chapter whenever tree is changed.
- Headings: Topic ending rather than question approach.
- "you" vs "we": More focus on we rather than you, especially in context of actually doing it together.
- Setup #305: Maybe put in appendix? Or only in online version? 
    - Actually, point to Carpentries or some other more frequently updated resource.
- f.string: Assign Greg to it.
- Greg will run through the whole thing as a first pass for editing, preferably in May.
- For diagrams, set up templates or something. 
    - Luke will look into it (maybe use draw.io or graphviz or whatever).
    - Need pdf and svg for print and online.
- We need cover images!


