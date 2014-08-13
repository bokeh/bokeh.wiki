|BEP 1| Issues and PRs management.|
|------|---------------------------|
|Author| Damián Avila|
|Status| WIP|
|Discussion| https://github.com/ContinuumIO/bokeh/issues/973 |

These are some guidelines to deal with our **Issues** and **Pull Requests**.

# Issues

**Issues** are classified by a `type` label, a `reso` (resolution) label, zero or more `tag` labels, and a `time` which is reflected in an associated milestone.

## Issue types

The first classification is `type`, which is one of four **mutually exclusive** type values:

* `type: bug`: to label an issue as a bug, you need to be able to reproduce it.
* `type: feature`: self-contained enhancements you want to work (or are working on).
* `type: discussion`: conversations about general problems, ideas, design, etc.
* `type: task`: things we need to be done.

New `type` values will only be considered after discussion in a new BEP, and must have accompanying documentation updates. 

## Issue resolutions

The next classification is `reso`, which is one of five **mutually exclusive** resolution status values:

* `reso: invalid`: to label an issue we could not reproduce it.
* `reso: wontfix`: we accept it as an true issue but for strong causes we decided not to fix it.
* `reso: upstream`: those issues depending on actions of other 3rd projects.
* `reso: duplicate`: when you have an already opened issue pointing to the same bug/problem.
* `reso: completed`, when the bug issue is solved by agreement on discussion or bugfixes.

New `reso` values will only be considered after discussion in a new BEP, and must have accompanying documentation updates. 

**All issues must be tagged with a resolution when they are closed** 

## Issue tags

The last classification is `tag`. These are **NON-mutually exclusive** classifiers that can be applied to an issue to provide more query resolution and cross-type grouping. These are the current `tag` values:

* `tag: docs`
* `tag: tests`
* `tag: py3`
* `tag: pypy`
* `tag: BEP`
* `tag: labels`

New `tag` values can be added more liberally, at the discretion of team members, but must have a corresponding issue (`type: task`, `tag: labels`) to document the change. 

## Issue timeline

We use Github milestones to represent a relative time-indexing classification.

We have four major **mutually exclusive** milestones with different features:

* `current: v.x.x.x`, representing the things we need get done for the immediate next release. This milestone is created any time a new version is released, incorporating all the desired **Issues** from the `short-term` milestone (see below) and it is closed immediately after the current release.
* `short-term`, representing the things we need to get done soon, but not before the next immediate release. This milestone is always open and it gets fed from the `long-term` milestone.
* `long-term`, representing the things we need to get done in a medium/large time frame (and, probably, needs bigger changes as a pre-requisite). This milestone is always open and it gets fed directly from the new (unmilestoned) group.
* `(unmilestoned)`, this is the default time-related classification for all the new **Issues** and we try to keep this set as low as possible. The **Issues** in this group can feed any milestone classification depending of the result of the contributors evaluation.

**Because of their *mutually exclusive* nature, you can add an issue to only one milestone (you don't have to worried about this because this is already enforced by Github).**

# Pull Requests

**PRs** are always associated/linked with **Issues**. The *natural* path is from **Issues** to **PRs**. But if you generated a new **PR** without an associated **Issue**, you have to create a new **Issue** for that PR to engage people in a general discussion, not the technical/review one which is performed in the PR itself.

We use Github labels with the prefix `status:` to represent/classify the **PR** status.
 
The **PRs** are classified by **mutually exclusive** labels, such as:

* `status: WIP`, a.k.a as work in progress **PRs**, things we want to expose to get some early feedback.
WIP PR can not be paused, because it is an "externalized" internal work, so it has to be the timing proposed by the developer submitting it. However, after 1 month (30 days) of inactivity and for *cleaning* purpose, the WIP PR will be closed.
* `status: ready`, the **PR** is ready for review.
* `status: accepted`, the **PR** was reviewed and accepted to be merged in the main repo.
* `status: paused`, the **PR** got paused after two weeks (14 days) without any activity.
* `status: rejected`, the **PR** was reviewed and rejected to be merge in the main repo.
* `status: superseded`, the **PR** was reviewed and contains useful ideas, so it is closed in favour of a new one.

**Because of their *mutually exclusive* nature, you can label an issue with only one `status`.**

Labels are notified by the Github notification engine, so it is useful to keep the status of each **PR** as close as possible with the *reality*, ie. if you realize that your **PR** needs more work after a first pass review, then change the label to `status: WIP`, so when you are ready again, you will change the label to `status: ready` and we will be notified to begin with a new round of reviews.

# Assignments

## **Issues**

Assignments are tightly synchronized with the milestone timing/organization:

* Our *form* of assignment is *soft* in terms that we work collaboratively in the problems/bugs resolution, and it can be change it several times taking into account the developer available time, technical skills, and other personal preferences. But it is *hard* commitment to keep on eye and look for the the resolution. **Issues** needs a resolution and the assigned developers needs to be sure to solve the issue by him/herself or with the help of others.
* All the **Issues** in the `current: v.x.x.x` milestone have to be assign them to somebody. When the issues are migrated from the `short-term` to the `current: v.x.x.x` one, the **need** to be assigned.
* **Issues** in the `short-term` milestone can (or not) be assigned. But it is good practice to look into them regularly an assign some of them to yourself if you believe or want to fix those selected **Issues**.
* **Issues** in the `long-term` milestone can not be assigned. It is a too long commitment with a low probability of occurrence, so it makes no sense to assign those issues until they began to migrate to the `short-term` milestone.

## **PRs**

We generally do not assign **PRs** for review because all we collaboratively participate in the review of all the **PRs** available at any time. Also, it does not make any sense to assign a **PR** to the developer who submitted that **PR**.

# Management

## self

You can label or assign issues, or change milestones at any time. We believe in your well-thought analysis of the situation and your choices. But we can also disagree... there is no problem, we can discuss about that and change things easily if we achieve the consensus. We encourage labelling as a self task and let the assignments and milestones for meeting time (see below).

## grouped

We have weekly meetings, and we need to keep some minutes of meeting to discuss about assignments and milestones because they are things that need a community consensus and it is more easily achieved in real time interaction/discussion. We can also discuss some labels, but we encourage labelling as a self task (see above).