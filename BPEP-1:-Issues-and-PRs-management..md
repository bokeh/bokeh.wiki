|BPEP 1| Issues and PRs management.|
|------|---------------------------|
|Author| Damián Avila|
|Status| WIP|

These are some guidelines to deal with our **Issues** and **PRs**.

**Issues** are classified by `type` and `time`:

We have a first layer of classification using four **mutually exclusive** major `types`:

* `type: bug`, to label an issue as a bug, you need to be able to reproduce it.
* `type: feature`, self-contained enhancements you want to work (or are working on).
* `type: discussion`, conversations about general problems, ideas, design, etc.
* `type: task`, things we need to be done.

We try to keep these types set as restricted as possible, so we are very conservative at the time to add a new one. 

>**Because of their *mutually exclusive* nature, you can label an issue with only one `type`.**

Then, we have a second layer of classification using **NON-mutually exclusive** `class` (classifiers), such as:

* `class: docs`
* `class: tests`
* `class: question`
* `class: upstream`
* `class: python3`
* `class: duplicate`
* `class: wontfix`
* `class: invalid`

We are open to add new `class` to this set of classifiers as soon as it represent a clear new group of issues. 

>**Because of their *NON-mutually exclusive* nature, you can label an issue with multiple `class`.**

