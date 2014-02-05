* Version number updates
  - `bokehjs/src/coffee/main.coffee`
  - `sphinx/conf.py`

* Update BokehJS release: 
  - `grunt release`
  - commit and push
  - upload to CDN

* Tagging: `git tag -a <version>`

* Documentation:
  - `build_all.sh`
  - `fab deploy:<user>`

* Build tarball: `python setup.py sdist`

* Conda packges