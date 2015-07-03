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

1. Create a devel build or release candidate.
   Go to the script folder and run:

   `./deploy.sh -d x.x.xdev`

   where `x.x.x` is the next version to release (replace `dev` by `rc` in case of release candidate). The process is completely automated on TravisCI, so after 25 min., you will see the packages on Binstar, the dev docs and the CDN updated. 

2. Setup the environments using the the test_matrix.py located in the bokeh/script folder

   Not working now... issue: 2486, please create the envs manually.

   ~~First, check you have the bokeh channel in your `.condarc` file, then:~~

   ~~python test_matrix.py -v <current_version> -p <previous_version> --keep~~

   ~~Use `--keep` for now to keep the envs and test if the server start (automatically detection is not implemented yet) and also to test the examples in the py27_conda_clean or/and py34_conda_clean (in one or all the platforms).~~

   You can also setup the envs manually and test the installation steps as follow:

   * Installation in **OSX**, **Linux** and **Win**:
     * **conda**: `conda install -c bokeh/channel/dev bokeh`
     * **pip**: `pip install --pre -i https://pypi.binstar.org/bokeh/channel/dev/simple bokeh --extra-index-url https://pypi.python.org/simple/`
     * **source**: go to https://binstar.org/bokeh/bokeh/files, download the tar.gz archive, unpack it, cd into the distribution root directory and run `python setup.py install`. You can also try pip-based installation from the tar.gz file with `pip install bokeh-0.X.X.dev.xxxxxx.tar.gz`.

   * Update in **OSX**, **Linux** and **Win**:
     * **conda**: `conda install bokeh` and then `conda update -c bokeh/channel/dev bokeh` 
     * **pip**: `pip install bokeh` and then `pip install --upgrade --pre -i https://pypi.binstar.org/bokeh/channel/dev/simple bokeh --extra-index-url https://pypi.python.org/simple/`

   Then, to run the test machinery, you will need to install some additional libraries.

   In conda envs, tests needs: 

   ```
   conda install nose mock blaze abstract-rendering beautiful-soup ipython scipy websocket-client multiuserblazeserver pillow
   ``` 

   and examples need:

   `conda install ggplot seaborn icalendar sympy`

   In pip envs, test needs:

   ```
   pip install nose mock blaze abstract-rendering beautifulsoup4 ipython scipy websocket-client multiuserblazeserver pillow
   ```

   >**Note**: additionally, you will need `h5py` and `pytables` (which are not easy installable with pip, you can use conda instead to get it)

   and examples need:

   `pip install ggplot seaborn icalendar sympy`

3. Test examples on **Chromium**, **Firefox** and **Safari**:

   You can use the automated tester located in the bokeh/scripts folder as follows:

   `BOKEH_BROWSER=firefox python interactive_tester.py -l /home/damian/miniconda3/envs/py34_conda_clean/Examples/bokeh/charts/file`

   In this case we test, with firefox, the `charts/file` directory. You can see here, that I pointed to the `Example/charts/file` directory in my `py34_conda_clean` test env. You should test all the directories inside the Example one (which are also listed in the test matrix spreadsheet).

   If you are testing notebooks, here you have a little trick:

   `ipython profile create runall`
   
   then

   `gedit ~/.ipython/profile_runall/static/custom/custom.js`

   (or use your own editor) and add this to the custom.js file:

   ```javascript 
   "using strict";

   require(["base/js/events"], function (events) {
     events.on("kernel_ready.Kernel", function () {
       IPython.notebook.execute_all_cells();
     });
   });
   ```

   and use the interactive script with the profile option:
   
   `python interactive_tester.py -l /home/damian/miniconda3/envs/testconda/Examples/bokeh/charts/notebook --notebook-options="--profile runall"`

   You can also pass the browser option here in the `--notebook-options="--profile runall --browser=firefox"`.

   And the ipynb will be run all after loading... 

   >**Note**: test not only plot/chart/app/site generation but also interactivity.

   You should report the problem in the test_matrix spreadsheet which will be available for each release process.

   If you are doing this manually and you are not using the envs generated by the test_matrix script, you have to be sure have the example dependencies installed (see above).

4. Documentation: 
   Check if documentation is up-to-date with new features, whether enough examples are provided and whether old ones can be erased or simplified.
   This includes:
   - Docstrings
   - Site docs: http://bokeh.pydata.org/
   - Tutorials: http://bokeh.pydata.org/tutorial/index.html
   - Gallery: http://bokeh.pydata.org/docs/gallery.html

   You can easily build the site with `make clean all` and see it with `make serve` 

   After the successful achievement of all these steps, you can follow with the second stage in this process, the Release itself.

## Release check list

You need to follow all the step described in the check-list to make a successful release.

Steps:

1. Create a release branch (e.g "release_x.y.z") to track all release candidates up to final release. Repeat steps 2 through 7 as necessary on the branch for each release candidate. Merge branch into master after final release.

2. Version number updates

   * `python scripts/version_update.py <version>`
   * `git add .`
   * `git commit -m "Updating bokehjs version to <version>."`

3. Update `CHANGELOG` and `sphinx/source/docs/release_notes.rst` and create a `<version>.rst` in `sphinx/source/docs/releases`

   * First check BEP 1 compliance with:
     `python scripts/issues.py -t <previous release tag>` -c`

   * Then you can get the formatted changelog:
     `python scripts/issues.py -t <previous release tag>` 

   * Finally add and commit the changes:
     `git add .`
     `git commit -m "Updating CHANGELOG and release notes to version <version>."`

4. Make a "release" PR

   * First push the branch
     `git push origin released_<version>`
   * Open the PR
   * Make people to review it!!
   * Merge the PR

5. Tagging: 

   * `git tag -a <version> -m "Release <version>`". 
   * `git push origin <version>`

6. Build tarball: 

   > **Note:** requires credentials for PyPI "bokeh" account

   * `python setup.py register sdist --formats=gztar,zip upload`

7. Conda packages (Ilan >> repo.continuum, Us >> Bokeh binstar)

   * Deployment of tagged packages to binstar is automated through TravisCI ;-)

8. Deploy documentation in `sphinx` directory:

   >**Note:** requires SSH key for "bokeh" account on pydata.org

   * `make clean all`
   * `fab deploy`

9. Upload BokehJS release (located in scripts directory):

   > **Note:** requires Rackspace username and APIkey.
   * `./upload_js_css.sh -t <version> -u username -k APIkey` 

10. Publish BokehJS to npmjs.org:

   >**Note:** requires credentials for npm account. You will need to run `npm adduser` and fill with the requested data the first time.

   In the bokehjs directory run (in some cases, you will need to run this with root provileges):

   * `npm publish --tag <version>`
   * `npm tag bokehjs@<version> latest`

11. (OPTIONAL) Update JSFiddle examples at `http://jsfiddle.net/user/bokeh/fiddles/` to new CDN links 

   > **Note:** requires credentials for jsfiddle "bokeh" account

   * To be done mainly on major releases.

12. Announcement
   * Message mailing lists:
     * anaconda@continuum.io
     * numpy-discussion@scipy.org
     * python-announce-list@python.org
     * pydata@googlegroups.com
     * bokeh@continuum.io
   * Update blog 
   * Tweet, HN, etc. 

   Here is a previous announcement email that can be used as a template if desired:

```
Hi all,

We are excited to announce the release of version 0.8.1 of Bokeh, an interactive web plotting library for Python... and other languages!  This minor release includes many bug fixes and docs improvements:

* Fixed HoverTool
* Fixed Abstract Rendering implementation and docs
* Fixed Charts gallery and docs
* Removed leftovers from the old plotting API implementation
* Some other minor docs fixes

See the CHANGELOG for full details.

If you are using Anaconda/minoconda, you can install with conda:

       conda install bokeh

Alternatively, you can install with pip:

       pip install bokeh

Developer builds are also now made available to get features in the hands of interested users more quickly. See the Developer Builds section in the documentation for more details.

BokehJS is also available by CDN for use in standalone Javascript applications:

* http://cdn.pydata.org/bokeh/release/bokeh-0.8.1.min.js
* http://cdn.pydata.org/bokeh/release/bokeh-0.8.1.min.css

Finally, BokehJS is also installable with the Node Package Manager at https://www.npmjs.com/package/bokehjs

Issues, enhancement requests, and pull requests can be made on the Bokeh Github page: https://github.com/bokeh/bokeh

Questions can be directed to the Bokeh mailing list: bokeh@continuum.io

Cheers!
```

And you are done! The Release process is complete!