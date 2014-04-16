1. Suggest creating release branch, e.g "release_x.y.z" to track all release candidates up to final release. Repeat steps 2 through 6 as necessary on the branch for each release candidate. Merge branch into master after final release.

2. Version number updates
  - `bokehjs/src/coffee/main.coffee`
  - `sphinx/source/conf.py`

3. Update BokehJS release in `bokehjs` directory: 
  - `grunt release`
  - `git add release`
  - `git commit -m"updating BokehJS release to <version>"`

4. Tagging: 
  - `git tag -a <version>`  
  - `git push --tags`

5. Build tarball: 
  - ***Note:*** requires credentials for PyPI "bokeh" account
  - `python setup.py register sdist --formats=gztar,zip upload`

6. Conda packges (Ilan)
  - deploy release candidates to binstar

7. Update `CHANGELOG` and `sphinx/source/docs/release_notes.rst`
  - `python changes.py -t <previous release tag` (located in scripts directory)

8. Deploy documentation in `sphinx` directory:
  - ***Note:*** requires SSH key for "bokeh" account on pydata.org
  - `make clean all`
  - `fab deploy:<user>`

9. Upload BokehJS release:
  - upload to CDN at `https://mycloud.rackspace.com` (Troy or Bryan)

10. (OPTIONAL) Update JSFiddle examples at `http://jsfiddle.net/user/bokeh/fiddles/` to new CDN links 
  - ***Note:*** requires credentials for jsfiddle "bokeh" account

11. Announcement
  - Message mailing lists: _bokeh_, _python-announce_,  _numpy_, _scipy_
  - Update blog 
  - Tweet, HN, etc. 