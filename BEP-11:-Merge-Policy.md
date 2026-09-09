|BEP 11    | Merge Policy                                |
|----------|---------------------------------------------|
|Authors   | Bryan Van de Ven                            |
|Status    | WIP                                         |
|Discussion| https://github.com/bokeh/bokeh/discussions/12423 |

This document describes required policies for merging pull requests in the Bokeh repository.

1. [Rationale](#rationale)
1. [Scope and responsibility](#scope-and-responsibility)
1. [Merging](#merging)
1. [Exceptions](#exceptions)

## Rationale

Bokeh's core team is small, geographically distributed, and primarily composed of volunteers. Reviewers are not always readily available, so the merge process needs to accommodate limited reviewer availability while giving team members an opportunity to raise concerns.

This policy establishes clear expectations about who performs merges and when. Responsibilities are described in [Scope and responsibility](#scope-and-responsibility), and approval and notice requirements are defined in [Merging](#merging).

## Background

There is a wide range of possibilities adopted by Open Source projects, ranging from "no-self merges allowed" to "two approvals required" to "anything goes". All of these are too extreme for our needs. Another common convention is: 

> PR authors are responsible for their own merges, once an approval is given by another team member.

Given the small size and volunteer nature of the Bokeh core team, this is still slightly too restrictive. 

BEP 11 proposes that [**@bokeh/core**](https://github.com/orgs/bokeh/teams/core) team members are responsible for merging their own Pull Requests, once one of these conditions is met:

* At least one review and approval is given, with no outstanding changes requested
* A notice of intention to merge has been stated with a reasonable timebox

## Scope and responsibility

For pull requests authored by a core team member, the author is normally responsible for performing the merge. Another core team member may merge the pull request at the author’s request or with their agreement.

Pull requests from contributors outside the core team require approval from a core team member and are merged by a core team member.

## General requirements

This policy does not waive required checks or other project policies. Pull requests must not be merged while substantive objections or explicit requests to postpone merging remain unresolved. This applies whether or not an approval has been given or a notice period has expired. Concerns should be resolved through discussion and agreement, or through the project’s decision-making process when necessary.

## Merging

### With approvals

A core team member may merge their own pull request after receiving approval from at least one other [**@bokeh/core**](https://github.com/orgs/bokeh/teams/core) team member, subject to the general requirements above. A separate notice period is not required.

### With notice of intent


When a reviewer is unavailable, a core team member may merge their own pull request after giving notice of intent to merge. The pull request must be ready for review, and the author must post a new comment tagging [@bokeh/core](https://github.com/orgs/bokeh/teams/core) that states a merge deadline at least 36 hours after the comment is posted.
If no substantive objection or request to postpone merging is raised, the author may merge after the deadline. A request for additional review time should be followed by agreement on a reasonable follow-up time.

Substantial changes after notice require renewed notice or approval of the updated pull request. Routine rebases and other changes that do not alter the substance of the proposal need not restart the notice period.

> [@bokeh/core](https://github.com/orgs/bokeh/teams/core) I intend to merge this PR after [date and time, UTC]. Please comment before then if you have concerns or need more time to review.

The timebox should be at least 36 hours to account for geographic disparity. 

## Exceptions

Pull requests limited to build, CI, or infrastructure changes may be merged without prior approval or the notice period. All other requirements of this policy still apply.
Authors should use the normal review or notice process when practical, especially for changes that substantially affect releases, security, or the development workflow.


|Date| Change|
|------|---------------------------|
