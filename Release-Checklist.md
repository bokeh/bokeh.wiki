1. Version number updates
  - `bokehjs/src/coffee/main.coffee`
  - `sphinx/source/conf.py`

2. Update BokehJS release in `bokehjs` directory: 
  - `grunt release`
  - `git add release`
  - `git commit -m"updating BokehJS release to <version>"`
  - upload to CDN at `https://mycloud.rackspace.com` (Troy or Bryan)

3. Update JSFiddle examples at `http://jsfiddle.net/user/bokeh/fiddles/` to new CDN links (OPTIONAL)

4. Tagging: `git tag -a <version>`  (remember to push with `git push --tags`)

5. Deploy documentation in `sphinx` directory:
  - ***Note***: requires SSH key for "bokeh" account on pydata.org
  - `make clean all`
  - `fab deploy:<user>`

6. Build tarball: `python setup.py register sdist --formats=gztar,zip upload`
  - ***Note***: requires credentials for PyPI "bokeh" account

7. Conda packges (Ilan)
  - deploy release candidates to binstar

8. Announcement
  - Message mailing lists: _bokeh_, _python-announce_,  _numpy_, _scipy_
  - Update blog 
  - Tweet, HN, etc. 