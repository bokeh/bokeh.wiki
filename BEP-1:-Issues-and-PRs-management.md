|BEP 1| Issues and PRs management.|
|------|---------------------------|
|Authors| Damián Avila, Bryan Van de Ven, Isaiah Akorita |
|Status| Implemented |
|Discussion| https://github.com/bokeh/bokeh/issues/973, https://github.com/bokeh/bokeh/discussions/14231 |

These are some guidelines to deal with our **Issues** and **Pull Requests** (**PR**'s).

# Issues

**Issues** are classified by having a `type` label and a `reso` (resolution) label. Issue may also optionally have any number of `tag` labels. Issues that are resolved as `reso: completed` will have a milestone associated. 

### Issue types

The first classification is `Type`, set using GitHub's _issue types_. Issues can have one of five *mutually exclusive* type values:

* `Bug`: a fix for a confirmed bug or unintended behavior 
* `Feature`: a self-contained enhancement or new feature
* `Task`: something that needs to be done that is not a bug or feature
* `Discussion`: discussion of general questions, ideas, design, etc.

New `Type` values will only be considered after discussion in an issues, and must have accompanying documentation updates. 

**All issues must be assigned a type as soon as possible, and before they are closed**

### Issue resolutions

The next classification is `reso`, set using a GitHub's _issue labels_. Issues can can have one of several *mutually exclusive* resolution status values:

* `reso: completed`: successful and complete bugfix, feature, or task.
* `reso: duplicate`: the issue has already been reported. (Link to original issue should be included)
* `reso: invalid`: the reported problem cannot be reproduced, or the requested feature or task is not appropriate 
* `reso: noaction`: a suggested feature or task that has been decided not to pursue
* `reso: norepro`: a reported problem that cannot be reproduced (can be re-ropened with new information)
* `reso: referred`: a general support question was referred to another forum for support
* `reso: upstream`: resolution depends on actions of other 3rd party projects
* `reso: wontfix`: determined to be a real issue, but for strong reasons the behavior will not be changed

New `reso` values will only be considered after discussion in an issue, and must have accompanying documentation updates. 

**All issues must be labeled with a resolution when they are closed. If issues are reopened the `reso` tag should be removed until they are closed again.** 

### Issue priority

All issues are assumed normal priority and don't have to be labeled explicitly. If there is a necessity to bring more attention to an issue, use the following label:

* `CRITICAL`: action on an issue must be taken before the next release (or may require a patch release).

### Issue platform

Another classification is `plat`, set using an issue label. These are optional, *NON-mutually exclusive* classifiers that can be applied to an issue to note a platform or browser specific dependency. These are the current `plat` values:

* `plat: chrome`
* `plat: firefox`
* `plat: ie`
* `plat: linux`
* `plat: mobile`
* `plat: osx`
* `plat: safari`
* `plat: windows`

### Issue tags

Issues may be labeled with informative tags. These are optional, *NON-mutually exclusive* classifiers that can be applied to an issue to provide more query resolution and cross-type grouping. Some examples of `tag` values are:

* `tag: BEP`
* `tag: API: models`
* `tag: API: plotting`
* `tag: component: bokehjs`
* `tag: component: docs`
* `tag: component: test`
* `tag: regression`
* `tag: server`

The full list of current tag can be viewed [here](https://github.com/bokeh/bokeh/labels?q=tag%3A).

New `tag` values can be added more liberally, at the discretion of team members. When changes to tags are made, a note should be left in the [Perpetual BEP-1 Tag Discussion](https://github.com/bokeh/bokeh/discussions/11411) to document the change.

### Other Labels

A few special labels exist to denote special specific situations:

* `GOOD FIRST ISSUE`: This issues represents self-contained work that would make a good introduction to project development for a new contributor. 

* `NEEDS MORE INFO`: The issue does not contain enough information to evaluate or act. Issues with this label applied may be closed after one week if additional information is not supplied (but may be re-opened later in case it is provided at a later date). 

### Milestones

We use Github milestones to proactively describe expected time-scales for **Issues**. 

* `x.y` or `x.y.z`: collects issues to resolve in the next release. It is closed immediately after the release is made.
* `(unmilestoned)`: Newly created **Issues** that do not yet have an associated milestone or are otherwise unplanned

If you start to work in an **Issue**, the milestone should be updated to reflect the expected release accordingly.

Full details about the process for milestones is described in [BEP 6: Branching Strategy](https://github.com/bokeh/bokeh/wiki/BEP-6:-Branching-Strategy).

# Pull Requests

**PR**'s are usually associated/linked with **Issues**. The *natural* path is from **Issue** to **PR**. But sometimes a new **PR** is created without an associated **Issue**. In such cases a new **Issue** should be created for that **PR** to engage people in a general discussion, not the technical review which is performed in the **PR** itself. 

When you open a **PR** and it has an associated **Issue**, you **have** to link to it at the top of the **PR** discussion (first message/post, otherwise it will not automatically close the **Issue** when the associated **PR** gets merged) with the next reference: `issues: fixes #xxxx`, where `xxxx` is the number of the associated **Issue** (you can associate more than one issue per **PR**). 

An associated **Issue** is required even if a **PR** does not need a discussion (trivial fixes, tasks, etc.) because only issues are tracked in milestones for release management. While starting with an **Issue** is not required before opening the **PR**, the **PR** author or reviewer must ensure that a corresponding **Issue** is created before the **PR** is merged. 

We use *mutually exclusive* Github labels with the prefix `status:` to classify **PR**'s.
 
* `status: accepted`: reviewed and accepted for merging
* `status: declined`: reviewed and rejected for merging
* `status: paused`: two weeks or more without any activity. A paused **PR** may be closed after 1 month of further inactivity.
* `status: ready`: ready for review
* `status: superseded`: reviewed and rejected in favor of a different **PR** for the same **Issue**
* `status: WIP`: work in progress, exposed for early feedback or discussion. WIP **PR**'s cannot be paused, however, after 30 days of inactivity, a WIP **PR** may be closed for housekeeping.

**All PR's must be tagged with a status at all times** 

Github notifies team member when labels are changed, so it is useful to keep the status of each **PR** as close as possible with the *reality*, e.g., if you realize that your **PR** needs more work after a first pass review, then change the label to `status: WIP`. When the **PR** is ready for review again, change the label to `status: ready` and the team will be notified to begin a new round of reviews.

### Milestones

We use Github milestones to retroactively describe when work actually was performed in **Pull Requests**.

At time of release, all **Issues** corresponding to Pull Requests that were merged and will be included in the release should be associated with the milestone for that release. Only include **Issues** in the milestone, this makes the milestone and project management experience smoother.

# AI Contribution Guidelines

Bokeh welcomes contributions from all community members. However, we've established guidelines regarding the use of AI tools in contributions to ensure quality and maintain the sustainability of the project for our maintainers.

## Acceptable AI Usage

We recognize that AI tools can be helpful in the development process. The following uses are acceptable:

- **Code suggestions and autocomplete**: Using AI-powered IDE features (like GitHub Copilot) for code completion and suggestions
- **Grammar and spelling checks**: Using AI to improve documentation clarity and fix typos
- **Learning and exploration**: Using AI to understand concepts, learn about APIs, or explore solutions to problems
- **Drafting initial approaches**: Using AI to brainstorm or draft initial implementations that you then review, understand, and refine

## Required Understanding and Disclosure

**You must understand any code or content you submit.** If you use AI tools to assist with your contribution:

- You should be able to explain how the code works and why you made specific choices
- You should review, test, and validate all AI-generated content before submitting
- You should be prepared to iterate on and fix issues with your contribution based on feedback
- Consider mentioning AI usage in your PR description if it was substantive, especially if asked

## Unacceptable Practices

The following practices create undue burden on maintainers and are not acceptable:

- **Opening pull requests without understanding the code**: Submitting AI-generated code that you cannot explain or debug
- **Mass submissions without quality**: Opening multiple pull requests simultaneously without proper review or understanding of each
- **Ignoring project processes**: 
  - Opening pull requests without a corresponding issue
  - Opening pull requests for un-triaged issues
  - Opening duplicate pull requests where one already exists
- **AI-generated comments and reviews**: Leaving generic or AI-generated comments on issues and pull requests without adding genuine insight
- **Copy-pasting AI responses**: Submitting AI-generated text without review or verification

## Why These Guidelines Matter

Maintainers invest significant volunteer time reviewing contributions. Low-quality or poorly understood submissions:

- Require extensive back-and-forth to understand the contributor's intent
- May introduce bugs or maintenance burden if merged without full understanding
- Take time away from reviewing high-quality contributions
- Can discourage maintainers and harm project sustainability

For more context, see [The Cost of AI in Open Source Maintenance](https://adrin.info/the-cost-of-ai-in-open-source-maintenance.html).

## Enforcement

Repeated violations of these guidelines may result in Code of Conduct enforcement actions, including temporary or permanent bans from the organization. 

If you believe you've been affected by an enforcement action in error, please reach out at [conduct.bokeh.org](https://conduct.bokeh.org).

## Questions?

If you're unsure whether your use of AI tools is appropriate, feel free to ask in:
- The issue or pull request itself
- [Bokeh Discourse](https://discourse.bokeh.org/)
- [Bokeh's contributor Slack](https://slack-invite.bokeh.org/)

# Assignments

## **Issues**

As a volunteer Open-Source project, we do make typically use assignments on issues, other than self-assignments. A self-assignment is a commitment to keep an eye on an **Issue** and help guide it towards a resolution (which may include re-assigning it to others). **Issues** need a resolution and the assigned developers should be sure to solve the issue themselves or see that is is directed to another team member.

## **Pull Requests**

We generally do not assign **PR**'s for review because everyone collaboratively participates in the review of all **PR**'s available at any given time. If a **PR** submitter would like to have input from particular team members, they should "ping" those individuals by referencing their GitHub username in the discussion, e.g `@janedoe`.

Additionally, when merging `status: accepted` PRs, the following plain-label annotations may be added to the PR as appropriate, to help classify and make PRs searchable according to specific criteria:

* `MIGRATION`: Changes or updates in this PR should be considered for inclusion in the Migration Guide of the next Release Notes.
* `PROTOCOL`: Changes or updates in this PR should involve the Bokeh wire protocol

# Management

## Individual

Bokeh is a volunteer Open Source project. Individual [Dev Team](https://github.com/bokeh/bokeh/wiki/BEP-4:-Project-Roles#development-team) members are largely self-directed according to their own discretion. Developers can label, self-assign, or change **Issue** milestones at any time. We believe in team member's well-thought analysis of the situation and choices. In cases of disagreement, this is simply an opportunity to achieve group consensus (see below). Everyone is especially encouraged to regard issue labeling as an individual task. 

## Group

Real time interaction/discussion is the most efficient way to achieve consensus. Accordingly, we have weekly meetings, with [recorded minutes](https://github.com/bokeh/pm/tree/master/minutes), for discussing current or upcoming work, milestones and releases, or anything that benefits from group discussion. Formal decision making is described in [BEP 7: Decision Making](https://github.com/bokeh/bokeh/wiki/BEP-7:-Decision-Making).

# Revisions

Changes to this document shall be recorded below:

|Date| Change|
|------------|---------------------------|
| 2020-07-11 | Update to reflect current practices |
| 2021-07-07 | Update for tags discussion |
| 2025-03-05 | Update to use Issue Types instead of `type: xxx` label, and require issues for all pull requests |
| 2025-11-28 | Update to add AI contribution guidelines |