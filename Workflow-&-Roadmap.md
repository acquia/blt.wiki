## Project Workflow

BLT uses [GitHub issues](https://github.com/acquia/blt/issues) visualized on a [Waffle.io Kanban board](https://waffle.io/acquia/blt) to development.

The Kanban board organizes issues into the following workflow states:
- Backlog
- Prioritized
- Ready
- In progress
- Done

Please use [GitHub keywords](https://help.github.com/articles/closing-issues-via-commit-messages/) (E.g., "Fixes #1") to automatically associate Pull Requests and commits with existing issues.

## Roadmap

The following is a list of BLT "Epics" and corresponding issues that are particularly prioritized for work.

#### Organization of roadmap
1. Epic
    - Goal 1
        - #100 Issue description
    - Goal 2
        - #101 Issue description

#### Epics

1. Acquia Pipelines integration.
    - Newly created BLT-based projects should have working Pipelines integration out-of-the-box. Pipelines should serve as a viable alternative to Travis CI.
        - [ ] Make full build (Javascript Behat tests included) pass on Acquia Pipelines.
    - Test Pipelines integration in BLT's own build process
        - [ ] #649: Execute Pipelines build during BLT tests
1. Configuration Management
    - Configuration Management approaches should be fully documented.
        - [ ] #846: Documentation: More comprehensive CM docs
    - BLT should support usage of the Config Split module
        - [ ] #854: Support for multiple CM approaches. 
        - [ ] #965: Support Config Split for environment-specific Core CMI.
1. Front End
    - All supported front end tools and the recommended front end approach should be fully documented.
        - [ ] #849 Documentation: frontend build process.
    - BLT should generated a Cog subtheme by default.
        - [ ] #761: Generating a subtheme in project set-up. Adding default front-end tasks