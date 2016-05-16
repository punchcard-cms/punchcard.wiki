Issues fall in to one of three categories:

* [User Stories](#user-stories)
* [Team Stories](#team-stories)
* [Bug Reports](#bug-reports)
* [Epics](#epics)
* [Stubs](#stubs)

## User Stories

[Create a User Story](https://github.com/punchcard-cms/punchcard/issues/new?title=%7B%7Bpersona%7D%7D%3A%20%7B%7Bneed%7D%7D&body=_As%20a_%20%7B%7Bpersona%7D%7D%20_I%20want_%20%7B%7Bneed%7D%7D%20_so%20that_%20%7B%7Brationale%7D%7D%0A%0A%60%60%60gherkin%0AFeature%3A%20%7B%7Bfeature%7D%7D%0A%20%20As%20a%20%7B%7Bpersona%7D%7D%0A%20%20I%20want%20%7B%7Bneed%7D%7D%0A%20%20So%20that%20%7B%7Brationale%7D%7D%0A%0A%20%20Scenario%3A%20%7B%7Bscenario%7D%7D%0A%20%20%20%20Given%20%7B%7Bthing%7D%7D%0A%20%20%20%20When%20%7B%7Baction%7D%7D%0A%20%20%20%20Then%20%7B%7Bresult%7D%7D%0A%60%60%60%0A%0A---%0A%0A-%20%5B%20%5D%20%7B%7Bfeature%7D%7D%2F%7B%7Bscenario%7D%7D)

The most common type of issue will likely be the user story. User stories describe the needs of a [user persona](Personas) for our project. User stories should be written in the following form:

```markdown
_As a_ {{user persona}} _I want_ {{need}} _so that_ {{rationale}}
```

Replace `{{user persona}}` with the name of the persona the need is for, `{{need}}` with the need, and `{{rationale}}` with the reason the persona has that need. Titles of User Stories should be in the form of `{{user persona}}: {{need}}` with the body including the full user story as above. 

User stories also need their requirements for being considered complete written out in addition to their user story. To do so, features and scenarios should be written to describe the expected behavior in [Gherkin](https://github.com/cucumber/cucumber/wiki/Gherkin) syntax. The following template can be used for writing a Gherkin behavior (copy the whole thing):

    ```gherkin
    Feature: 
      As a 
      I want 
      So that 
    
      Scenario: 
        Given
        When 
        Then 
    ```

User stories should have a [task list](https://github.com/blog/1375%0A-task-lists-in-gfm-issues-pulls-comments) created with each feature/scenario pair from the Gherkin behaviors as tasks in order to track progress on each behavior.

#### Done

A User Story is considered _done_ when all feature/scenario pairs defined in the issue have been completed with passing tests for said functionality.

## Team Stories


[Create a Team Story](https://github.com/punchcard-cms/punchcard/issues/new?title=%7B%7Bpersona%7D%7D%3A%20%7B%7Bneed%7D%7D&body=_As%20a_%20%7B%7Bpersona%7D%7D%20_I%20want_%20%7B%7Bneed%7D%7D%20_so%20that_%20%7B%7Brationale%7D%7D%0A%0A%60%60%60gherkin%0AFeature%3A%20%7B%7Bfeature%7D%7D%0A%20%20As%20a%20%7B%7Bpersona%7D%7D%0A%20%20I%20want%20%7B%7Bneed%7D%7D%0A%20%20So%20that%20%7B%7Brationale%7D%7D%0A%0A%20%20Scenario%3A%20%7B%7Bscenario%7D%7D%0A%20%20%20%20Given%20%7B%7Bthing%7D%7D%0A%20%20%20%20When%20%7B%7Baction%7D%7D%0A%20%20%20%20Then%20%7B%7Bresult%7D%7D%0A%60%60%60%0A%0A---%0A%0A-%20%5B%20%5D%20%7B%7Bfeature%7D%7D%2F%7B%7Bscenario%7D%7D)

Team stories represent work that does not directly provide value to the end user. This can be design thinking activities, like To-be scenarios or hills workshops, or generative research. This could also include site/product infrastructure tasks. 

Other than the user being a team member, the only distinction between this and a user story is the label `team story`.  

#### Done

A Team Story is considered _done_ when all feature/scenario pairs defined in the issue have been completed. Where tests make sense, tests should be written (and pass) for each feature/scenario pair.

## Bug Reports

[Create a Bug Report](https://github.com/punchcard-cms/punchcard/issues/new?title=Issue%3A%20%7B%7Bshort%20description%7D%7D&body=%7B%7BLong%20description%20of%20issue%7D%7D%0A%0A%23%23%20Steps%20for%20Reproducing%0A%0A-%20%7B%7BStep%201%7D%7D%0A-%20%7B%7BStep%202%7D%7D%0A-%20%7B%7BStep%203%7D%7D%0A%0A%23%23%20Screenshots%0A%0A%23%23%23%20%7B%7BStep%201%7D%7D%0A%0A!%5BScreenshot%20of%20Step%201%5D(url%2Fto%2Fscreenshot)%0A%0A%23%23%23%20%7B%7BStep%202%7D%7D%0A%0A!%5BScreenshot%20of%20Step%202%5D(url%2Fto%2Fscreenshot)%0A%0A%23%23%23%20%7B%7BStep%203%7D%7D%0A%0A!%5BScreenshot%20of%20Step%203%5D(url%2Fto%2Fscreenshot)%0A%0A%23%23%20Affected%20Browsers%0A%0A-%20%7B%7BChrome%2047%20on%20Mac%2010.11%7D%7D%20%2F%20%7B%7BProduction%2C%20Development%7D%7D%0A-%20%7B%7BChrome%2047%20on%20Windows%2010%7D%7D%20%2F%20%7B%7BProduction%2C%20Development%7D%7D%0A-%20%7B%7BFirefox%2038.4%20on%20Mac%2010.11%7D%7D%20%2F%20%7B%7BDevelopment%7D%7D)

Bug reports represent a [problem](https://github.com/punchcard-cms/punchcard/wiki/Label-Style-Guide#problems) in one of our [environments](https://github.com/punchcard-cms/punchcard/wiki/Label-Style-Guide#environment). If the problem exists because something isn't working as it was designed and implemented to work, it should be filed as a bug report. If the problem exists because something isn't working as expected or working as liked but _is_ working as it was designed and implemented to work, it should be filed as a [user story](#user-story).

Titles of bug reports should be in the form of `Issue: {{short description}}` with `{{short description}}` being a very short (5-10 word) description of the issue. Bug reports should all include the following information:

* Long description of issue
* Step-by-step instructions on how to reproduce the issue
* Screenshots and if possible animated GIFs (ideally at least one for every step)
* Browsers, browser versions, operating systems, and operating system versions affected
* Environments affected

#### Done

A Bug Report is considered _done_ when the described issue no longer manifests itself in the described browsers/versions and environments, as well as having passing tests written for the bug.

## Epics

[Create an Epic](https://github.com/punchcard-cms/punchcard/issues/new?title=Epic%3A%20%7B%7Bneed%7D%7D&body=_As%20a_%20%7B%7Bpersona%7D%7D%20_I%20want_%20%7B%7Bneed%7D%7D%20_so%20that_%20%7B%7Brationale%7D%7D%0A%0A-%20%5B%20%5D%20%7B%7BIssue%20Title%7D%7D%20(%7B%7Burl%20of%20issue%7D%7D)%0A-%20%5B%20%5D%20%7B%7BIssue%20Title%7D%7D%20(%7B%7Burl%20of%20issue%7D%7D)%0A-%20%5B%20%5D%20%7B%7BIssue%20Title%7D%7D%20(%7B%7Burl%20of%20issue%7D%7D))

An [epic](https://github.com/punchcard-cms/punchcard/wiki/Label-Style-Guide#epics) is a collection of [user stories](#user-stories) and [team stories](#team-stories) that together track a larger desired outcome change for one or many user personas. Epics should be constructed identically to user stories, with the exception that instead of Gherkin behaviors and Gherkin driven task lists, the task lists should be the titles of tracked user stories with links to said user stories.

#### Done

An Epic is considered _done_ when all linked stories have been closed.

---

## Stubs

Any issue filed that does not follow the structure of a User Story, Bug Report, or Epic is considered a stub and needs to be rewritten to align with one of those issue types.