0. [Pre-release testing Checklist](https://github.com/ContinuumIO/bokeh/wiki/Pre-release-testing-Checklist). You have to perform a pre-release testing over a devel build at least 3-7 days before the release date.

1. Suggest creating release branch, e.g "release_x.y.z" to track all release candidates up to final release. Repeat steps 2 through 7 as necessary on the branch for each release candidate. Merge branch into master after final release.

2. Version number updates
  - `bokehjs/src/coffee/main.coffee`
  - `bokehjs/package.json`
  - `sphinx/source/conf.py`
  - `git add .`
  - `git commit -m"Updating Bokeh to <version>"`

3. Update BokehJS release in `bokehjs` directory: 
  - `grunt release`
  - `git add release`
  - `git commit -m"Updating BokehJS release to <version>"`

4. Update `CHANGELOG` and `sphinx/source/docs/release_notes.rst`
  - `python changes.py -t <previous release tag>` (located in scripts directory)
  - `git add .`
  - `git commit -m"Updating CHANGELOG and release notes to <version>."`

5. Tagging: 
  - `git tag -a <version>`  
  - `git push --tags`

6. Build tarball: 
  - ***Note:*** requires credentials for PyPI "bokeh" account
  - `python setup.py register sdist --formats=gztar,zip upload`

7. Conda packges (Ilan)
  - deploy release candidates to binstar

8. Deploy documentation in `sphinx` directory:
  - ***Note:*** requires SSH key for "bokeh" account on pydata.org
  - `make clean all`
  - `fab deploy:bokeh`

9. Upload BokehJS release:
  - Rename the css and js files including version, ie. `bokeh-[version].js`
  - upload to CDN at `https://mycloud.rackspace.com` (Troy or Bryan)

10. Publish BokehJS to npmjs.org:
  - ***Note:*** requires credentials for npm account. You will need to run `npm adduser` and fill with the requested data the first time.
  - `npm publish --tag <version>`

11. (OPTIONAL) Update JSFiddle examples at `http://jsfiddle.net/user/bokeh/fiddles/` to new CDN links 
  - To be done mainly on major releases.
  - ***Note:*** requires credentials for jsfiddle "bokeh" account

12. Announcement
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
On behalf of the Bokeh team, I am very happy to announce the release of Bokeh version 0.5.2!

Bokeh is a Python library for visualizing large and realtime datasets on the web.
Its goal is to provide to developers (and domain experts) with capabilities to easily create novel and powerful visualizations that extract insight from local or remote (possibly large) data sets, and to easily publish those visualization to the web for others to explore and interact with.

This release includes many bug fixes and improvements over our last recent 0.5.1 release:

  * New Layout system using kiwi.js constraint solver
  * Improved automated testing infrastructure
  * Abstract Rendering testing, server-side downsample fixes and ISO Contours
  * New “dashboard-like” example: https://github.com/ContinuumIO/bokeh/blob/master/examples/app/applet/stock_example.py

See the CHANGELOG for full details.

In upcoming releases, you should expect to see new layout capabilities (multiple axes, colorbar axes, better grid plots and improved annotations), new tools, more widgets and more charts, as well as an Object Query API, R language bindings, Blaze integration and cloud hosting for Bokeh apps.

Don't forget to check out the full documentation, interactive gallery, and tutorial at

    http://bokeh.pydata.org

as well as the new Bokeh IPython notebook nbviewer index (including all the tutorials) at:

    http://nbviewer.ipython.org/github/ContinuumIO/bokeh-notebooks/blob/master/index.ipynb

If you are using Anaconda, you can install with conda:

    conda install bokeh

Alternatively, you can install with pip:

    pip install bokeh

BokehJS is also available by CDN for use in standalone javascript applications:

    http://cdn.pydata.org/bokeh-0.5.2.min.js
    http://cdn.pydata.org/bokeh-0.5.2.min.css

Issues, enhancement requests, and pull requests can be made on the Bokeh Github page: https://github.com/continuumio/bokeh

Questions can be directed to the Bokeh mailing list: bokeh@continuum.io

If you have interest in helping to develop Bokeh, please get involved!

Cheers.

Damián.
```