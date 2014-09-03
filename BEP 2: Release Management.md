|BEP 2| Issues and PRs management.|
|------|---------------------------|
|Authors| Damián Avila, Bryan Van de Ven |
|Status| WIP |
|Discussion| https://github.com/ContinuumIO/bokeh/issues/1107 |

The aim of this BEP is to make our release process better not only specifying all the steps included but also, and more importantly, discussing about all of them to minimize the *bugs surface* after each release point. 

We have a two-step release process:
* [Pre-release testing check list](https://github.com/ContinuumIO/bokeh/wiki/Pre-release-testing-check-list).

[COMMENT (BEV) : I think all this information should be inline in this one document.]

This is mainly a testing check-list where we test the generation, upload, download, installation and function of a devel build which would be essentially our base to generated the tagged release point. 

We can not add new enhancement after this devel build is uploaded but we can add documentation and tests, and obviously, we also have to fix the bugs raised in this testing period of time. 

* [Release check list](https://github.com/ContinuumIO/bokeh/wiki/Release-check-list).

[COMMENT (BEV) : Same here.]

This is the release process itself. You need to follow all the step described in the check-list to make a successful release.