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
  - Hided by default, log-in into PyPi and unhide it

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

> I am happy to announce the release of Bokeh version 0.4.2!
> 
> Bokeh is a Python library for visualizing large and realtime datasets on the web.  Its goal is to provide elegant, concise construction of novel graphics in the style of Protovis/D3, while delivering high-performance interactivity to thin clients.  Bokeh includes its own Javascript library (BokehJS) that implements a reactive scenegraph representation of the plot, and renders efficiently to HTML5 Canvas. Bokeh works well with IPython Notebook, but can generate standalone graphics that embed into regular HTML.
> 
> Check out the full documentation, interactive gallery, and tutorial at
> 
>    http://bokeh.pydata.org
> 
> If you are using Anaconda, you can install with conda:
> 
>     conda install bokeh
> 
> Alternatively, you can install with pip:
> 
>     pip install bokeh
> 
> Some of the new features in this release include:
> 
> * Additional Matplotlib and Seaborn compatibility (PolyCollection)
> * Extensive tutorial with exercises and solutions added to docs
> * new %bokeh magic for improved IPython notebook integration
> * Windows support for bokeh-server with two new storage backends (in-memory and shelve)
> 
> Also, we've fixed lots of little bugs - see the CHANGELOG for full details.
> 
> BokehJS is also available by CDN for use in standalone javascript applications:
> 
>     http://cdn.pydata.org/bokeh-0.4.2.js
>     http://cdn.pydata.org/bokeh-0.4.2.css
>     http://cdn.pydata.org/bokeh-0.4.2.min.js
>     http://cdn.pydata.org/bokeh-0.4.2.min.css
> 
> Some examples of BokehJS use can be found on the Bokeh JSFiddle page:
> 
>     http://jsfiddle.net/user/bokeh/fiddles/
> 
> The release of Bokeh 0.5 is planned for late March. Some notable features we plan to include are:
> 
> * Abstract Rendering for semantically meaningful downsampling of large datasets
> * Better grid-based layout system, using Cassowary.js
> * More MPL/Seaborn/ggplot.py compatibility and examples
> * Additional tools, improved interactions, and better plot frame
> * Touch support
> 
> Issues, enhancement requests, and pull requests can be made on the Bokeh Github page: https://github.com/continuumio/bokeh
> 
> Questions can be directed to the Bokeh mailing list: bokeh@continuum.io
> 
> Special thanks to recent contributors: 