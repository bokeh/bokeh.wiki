* Version number updates
  - `bokehjs/src/coffee/main.coffee`
  - `sphinx/conf.py`

* Update BokehJS release in `bokehjs` directory: 
  - `grunt release`
  - `git add release`
  - `git commit -m"updating BokehJS release to <version>"`
  - upload to CDN at `https://mycloud.rackspace.com` (Troy or Bryan)

* Update JSFiddle examples at `http://jsfiddle.net/user/bokeh/fiddles/` to new CDN links

* Tagging: `git tag -a <version>`

* Deploy documentation in `sphinx` directory:
  - `build_all.sh`
  - `fab deploy:<user>`

* Build tarball: `python setup.py sdist`

* Conda packges (Ilan)

* Announcement
  - Message mailing lists: bokeh, python-announce,  numpy, scipy
  - Update blog 
  - Tweet, HN, etc. 