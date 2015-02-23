|BEP 2| Issues and PRs management.|
|------|---------------------------|
|Authors| Damián Avila, Bryan Van de Ven |
|Status| Implemented |
|Discussion| https://github.com/ContinuumIO/bokeh/issues/1107 |

The aim of this BEP is to make our release process better not only specifying all the steps included but also, and more importantly, discussing about all of them to minimize the *bugs surface* after each release point. 

We have a two-stage release process, the first one is a full-testing check-list:

## Pre-release testing check list

This is mainly a testing check-list where we test the generation, upload, download, installation and function of a devel build which would be essentially our base to generated the tagged release point. 

We can not add new enhancement after this devel build is uploaded but we can add documentation and tests, and obviously, we also have to fix the bugs raised in this testing period of time. 

Steps:

1. Create a devel build and upload to binstar. Also upload the devel docs to the Bokeh site.

    a. Create a "dev" branch

    b. Version number updates
      - `python version_update.py <version>-dev` (located in scripts directory)
      - `git add .`
      - `git commit -m "Updating Bokeh to <version>-dev"`

    c. `./build_and_upload.sh -u username -k APIkey`

**Note**: This script requires Rackspace username and APIkey credentials. The script also upload the devel docs into `http://bokeh.pydata.org/en/dev/` (requires SSH key for "bokeh" account on pydata.org).

2. Installation in **OSX**, **Linux** and **Win**:
    * **conda**: `conda install -c bokeh/channel/dev bokeh`
    * **pip**: `pip install --pre -i https://pypi.binstar.org/bokeh/channel/dev/simple bokeh --extra-index-url https://pypi.python.org/simple/`
    * **source**: go to https://binstar.org/bokeh/bokeh/files, download the tar.gz archive, unpack it, cd into the distribution root directory and run `python setup.py install`. You can also try pip-based installation from the tar.gz file with `pip install bokeh-0.X.X.dev.xxxxxx.tar.gz`.

3. Update in **OSX**, **Linux** and **Win**:
    * **conda**: `conda install bokeh` and then `conda update -c bokeh/channel/dev bokeh` 
    * **pip**: `pip install bokeh` and then `pip install --upgrade --pre -i https://pypi.binstar.org/bokeh/channel/dev/simple bokeh --extra-index-url https://pypi.python.org/simple/`

4. Documentation: 
    Check if documentation is up-to-date with new features, whether enough examples are provided and whether old ones can be erased or simplified.
   This includes:
   - Docstrings
   - Site docs: http://bokeh.pydata.org/
   - Tutorials: http://bokeh.pydata.org/tutorial/index.html
   - Gallery: http://bokeh.pydata.org/docs/gallery.html

   You can easily build the site with `make clean all` and see it with `make serve` 

5. General tests and examples on **Chromium**, **Firefox** and **Safari**:

**Note**: You need to install some additional libraries to test all the machinery:

In conda py27 naive, tests needs: 

    nose
    mock
    beautiful-soup
    abstract-rendering
    websocket-client

    ggplot
    seaborn
    icalendar
    sympy

    pip
    arraymanagement (from pip)
    PIL (for AR)

In conda py34 naive, test needs:

    nose
    mock
    beautiful-soup
    abstract-rendering

    ggplot
    seaborn
    icalendar
    sympy

In pip py27 naive, test needs:

    nose
    mock
    beautifulsoup4
    abstract-rendering
    scipy

In pip py34 naive, test needs:

    nose
    mock
    beautifulsoup4
    abstract-rendering (installation in py34 with pip is currently failing)
    scipy

**Note**: test not only plot/chart/app/site generation but also interactivity.

    **Apps**:
    * examples/app/crossfilter
    * examples/app/slider_applet
    * examples/app/stocks_applet

    **Embed**:
    * examples/embed/simple
    * examples/embed/slideshow
    * examples/embed/spectogram
    * examples/embed/*.*

    **CLI**:
    * examples/cli/*.*

    **MPL-based compatibility**:
    * examples/compat/ggplot
    * examples/compat/mpl	
    * examples/compat/pandas
    * examples/compat/seaborn

    **High level API**:
    * examples/charts

    **Medium level API**:
    * examples/plotting/file
    * examples/plotting/server
    * examples/plotting/notebook

    **Low level API**:
    * examples/glyphs

    **Notebooks publishing**:
    * nbconversion/nbviewer

After the successful achievement of all these steps, you can follow with the second stage in this process, the Release itself:

## Release check list

You need to follow all the step described in the check-list to make a successful release.

Steps:

1. Create a release branch (e.g "release_x.y.z") to track all release candidates up to final release. Repeat steps 2 through 7 as necessary on the branch for each release candidate. Merge branch into master after final release.

2. Version number updates
  - `python version_update.py <version>` (located in scripts directory)
  - `git add .`
  - `git commit -m "Updating Bokeh to <version>"`

3. Update `CHANGELOG` and `sphinx/source/docs/release_notes.rst` and create a `<version>.rst` in `sphinx/source/docs/releases`

   First check BEP 1 compliance with:
  - `python issues.py -t <previous release tag>` -c (located in scripts directory)

   Then you can get the formatted changelog:
  - `python issues.py -t <previous release tag>` 

   Finally add and commit the changes:
  - `git add .`
  - `git commit -m "Updating CHANGELOG and release notes to <version>."`

4. Tagging: 
  - `git tag -a <version>` Note: For rc candidates use the form `number-rc`, ie, `0.6.1-rc`. 
  - `git push --tags`

5. Build tarball: 
  - **Note:** requires credentials for PyPI "bokeh" account
  - `python setup.py register sdist --formats=gztar,zip upload`

6. Conda packges (Ilan)
  - deploy release candidates to binstar

7. Deploy documentation in `sphinx` directory:
  - **Note:** requires SSH key for "bokeh" account on pydata.org
  - `make clean all`
  - `fab deploy`

8. Upload BokehJS release:
  - **Note:** requires Rackspace username and APIkey.
  - `./upload_js_css.sh -u username -k APIkey` (located in scripts directory)

9. Publish BokehJS to npmjs.org:
  - ***Note:*** requires credentials for npm account. You will need to run `npm adduser` and fill with the requested data the first time.

  In the bokehjs directory run (in some cases, you will need to run this with root provileges):
  - `npm publish --tag <version>`
  - `npm tag bokehjs@<version> latest`

10. (OPTIONAL) Update JSFiddle examples at `http://jsfiddle.net/user/bokeh/fiddles/` to new CDN links 
  - To be done mainly on major releases.
  - ***Note:*** requires credentials for jsfiddle "bokeh" account

11. Announcement
  - Message mailing lists:
        * anaconda@continuum.io
        * numpy-discussion@scipy.org
        * python-announce-list@python.org
        * pydata@googlegroups.com
        * bokeh@continuum.io
  - Update blog 
  - Tweet, HN, etc. 

Here is a previous announcement email that can be used as a template if desired:

```
On behalf of the Bokeh team, I am very happy to announce the release of Bokeh version 0.7!

Bokeh is a Python library for visualizing large and realtime datasets on the web.
Its goal is to provide to developers (and domain experts) with capabilities to easily create novel and powerful visualizations that extract insight from local or remote (possibly large) data sets, and to easily publish those visualization to the web for others to explore and interact with.

This release includes many major new features:

* IPython widgets and animations without a Bokeh server
* Touch UI working for tools on mobile devices
* Vastly improved linked data table
* More new (and improving) bokeh.charts (high level charting interface)
* Color mappers on the python side
* Improved toolbar
* Many new tools: lasso, poly, and point selection, crosshair inspector

Check our blog post: http://continuum.io/blog/bokeh-0.7, to watch some of these tools in action! And you can also see the CHANGELOG for full details.

We would like to mention that the Github Organization for Bokeh is growing! This organization was already home to bokeh-scala and bokeh.jl, and now the Bokeh project itself has a new home there as well, located at https://github.com/bokeh/bokeh. Anyone interested in developing new language bindings for Bokeh is encouraged to contact us about hosting your project under this organization.

Also, the release of Bokeh 0.8 should happen in early 2015. Some notable features we intend to work on are:

* Simplifying production and multi-user Bokeh server deployments
* Colorbar axis and axis location inspectors
* Better support for maps and projections

As usual, don't forget to check out the full documentation, interactive gallery, and tutorial at

    http://bokeh.pydata.org

as well as the Bokeh IPython notebook nbviewer index (including all the tutorials) at:

    http://nbviewer.ipython.org/github/bokeh/bokeh-notebooks/blob/master/index.ipynb

To install the latest release, if you are using Anaconda, you can install it with conda:

    conda install bokeh

Alternatively, you can install it with pip:

    pip install bokeh

BokehJS is also available by CDN for use in standalone Javascript applications:

    http://cdn.pydata.org/bokeh-0.7.0.min.js
    http://cdn.pydata.org/bokeh-0.7.0.min.css

Finally, BokehJS is also installable with the Node Package Manager.

Issues, enhancement requests, and pull requests can be made on the Bokeh Github page: https://github.com/bokeh/bokeh

Questions can be directed to the Bokeh mailing list: bokeh@continuum.io

Thank you for your attention!

Damián
```

And you are done! The Release process is complete!