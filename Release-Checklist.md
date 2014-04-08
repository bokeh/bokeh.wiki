* Version number updates
  - `bokehjs/src/coffee/main.coffee`
  - `sphinx/source/conf.py`

* Update BokehJS release in `bokehjs` directory: 
  - `grunt release`
  - `git add release`
  - `git commit -m"updating BokehJS release to <version>"`
  - upload to CDN at `https://mycloud.rackspace.com` (Troy or Bryan)

* Update JSFiddle examples at `http://jsfiddle.net/user/bokeh/fiddles/` to new CDN links (OPTIONAL)

* Tagging: `git tag -a <version>`  (remember to push with `git push --tags`)

* Deploy documentation in `sphinx` directory:
  - `make clean all`
  - `fab deploy:<user>`

* Build tarball: `python setup.py sdist`

* Conda packges (Ilan)
  - deploy release candidates to binstar

* Announcement
  - Message mailing lists: _bokeh_, _python-announce_,  _numpy_, _scipy_
  - Update blog 
  - Tweet, HN, etc. 