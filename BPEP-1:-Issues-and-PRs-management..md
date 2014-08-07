|BPEP 1| Issues and PRs management.|
|------|---------------------------|
|Author| Damián Avila|
|Status| WIP|
|Discussion| https://github.com/ContinuumIO/bokeh/issues/973 |

These are some guidelines to deal with our **Issues** and **PRs**.

# Issues

**Issues** are classified by `type/class` and `time`.

## `type/class`

We use Github labels with the prefix `type:` and `class:` to represent two different layers of classification.

We have a first layer of classification using four **mutually exclusive** major `types`:

* `type: bug`, to label an issue as a bug, you need to be able to reproduce it.
* `type: feature`, self-contained enhancements you want to work (or are working on).
* `type: discussion`, conversations about general problems, ideas, design, etc.
* `type: task`, things we need to be done.

We try to keep these types set as restricted as possible, so we are very conservative at the time to add a new one. 

**Because of their *mutually exclusive* nature, you can label an issue with only one `type`.**

Then, we have a second layer of classification using **NON-mutually exclusive** `class` (classifiers), such as:

* `class: docs`
* `class: tests`
* `class: question`
* `class: upstream`
* `class: python3`
* `class: duplicate`
* `class: wontfix`
* `class: invalid`

We are open to add new `class` to this set of classifiers as soon as it represent a clear new group of **Issues**. 

**Because of their *NON-mutually exclusive* nature, you can label an issue with multiple `class`.**

Finally, **Issues** forcedly needs to have a `type`, but they can live without a `class` as long as a new group including them arises.

## `time`

We use Github milestones to represent a relative time-indexing classification.

We have four major **mutually exclusive** milestones with different features:

* `current: v.x.x.x`, representing the things we need get done for the immediate next release. This milestone is created any time a new version is released, incorporating all the desired **Issues** from the `short-term` milestone (see below) and it is closed immediately after the current release.
* `short-term`, representing the things we need to get done soon, but not before the next immediate release. This milestone is always open and it gets fed from the `long-term` milestone.
* `long-term`, representing the things we need to get done in a medium/large time frame (and, probably, needs bigger changes as a pre-requisite). This milestone is always open and it gets fed directly from the new (unmilestoned) group.
* `(unmilestoned)`, this is the default time-related classification for all the new **Issues** and we try to keep this set as low as possible. The **Issues** in this group can feed any milestone classification depending of the result of the contributors evaluation.

**Because of their *mutually exclusive* nature, you can add an issue to only one milestone (you don't have to worried about this because this is already enforced by Github).**

# PRs

**PRs** are always associated/linked with **Issues**. The *natural* path is from **Issues** to **PRs**. But if you generated a new **PR** without an associated *Issue**, you have to create a new **Issue** for that PR to engage people in a general discussion, not the technical/review one which is performed in the PR itself.

We use Github labels with the prefix `status:` to represent/classify the **PR** status.
 
The **PRs** are classified by **mutually exclusive** labels, such as:

* `status: WIP`, a.k.a as work in progress **PRs**, things we want to expose to get some early feedback.
* `status: ready`, the **PR** is ready for review.
* `status: accepted`, the **PR** was reviewed and accepted to be merged in the main repo.
* `status: paused`, the **PR** got paused after two weeks without any activity.
* `status: rejected`, the **PR** was reviewed and rejected to be merge in the main repo.
* `status: superseded`, the **PR** was reviewed and contains useful ideas, so it is closed in favour of a new one.

**Because of their *mutually exclusive* nature, you can label an issue with only one `status`.**

Labels are notified by the Github notification engine, so it is useful to keep the status of each **PR** as close as possible with the *reality*, ie. if you realize that your **PR** needs more work after a first pass review, then change the label to `status: WIP`, so when you are ready again, you will change the label to `status: ready` and we will be notified to begin with a new round of reviews.

# Assignments

TODO
