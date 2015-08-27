|BEP 2| Issues and PRs management.|
|------|---------------------------|
|Authors| Damián Avila, Bryan Van de Ven |
|Status| Implemented |
|Discussion| https://github.com/ContinuumIO/bokeh/issues/1107 |

The aim of this BEP is to make our release process better not only specifying all the steps included but also, and more importantly, discussing about all of them to minimize the *bugs surface* after each release point. 

We have a two-stage release process, the first one is a full-testing check-list:

## Pre-release testing check list

This is mainly a testing check-list where we test the generation, upload, download, installation and function of a devel build which would be essentially our base to generated the tagged release point. 

We cannot add new enhancement after this devel build is uploaded but we can add documentation and tests, and obviously, we also have to fix the bugs raised in this testing period of time. 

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
     * **pip**: `pip install --pre -i https://pypi.anaconda.org/bokeh/channel/dev/simple bokeh --extra-index-url https://pypi.python.org/simple/`
     * **source**: go to https://anaconda.org/bokeh/bokeh/files, download the tar.gz archive, unpack it, cd into the distribution root directory and run `python setup.py install`. You can also try pip-based installation from the tar.gz file with `pip install bokeh-0.X.X.dev.xxxxxx.tar.gz`.

   * Update in **OSX**, **Linux** and **Win**:
     * **conda**: `conda install bokeh` and then `conda update -c bokeh/channel/dev bokeh` 
     * **pip**: `pip install bokeh` and then `pip install --upgrade --pre -i https://pypi.anaconda.org/bokeh/channel/dev/simple bokeh --extra-index-url https://pypi.python.org/simple/`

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

1. Write the release highlights in `sphinx/source/docs/releases/<release tag>.rst` (according the the format already shown in previous releases) and update `sphinx/source/docs/release_notes.rst` with the new release file.

2. Validate the CHANGELOG, checking BEP-1 compliance with:

     `python scripts/issues.py -p <previous release tag> -c`

3. Go to the `scripts` folder and run (python 2 for now because a bug in ``issues.py``):

    ` ./deploy.sh -p 0.9.0 -r 0.9.1`

4. (OPTIONAL) Update JSFiddle examples at `http://jsfiddle.net/user/bokeh/fiddles/` to new CDN links 

   > **Note:** requires credentials for jsfiddle "bokeh" account

   * To be done mainly on major releases.

5. Announcement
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

On behalf of the Bokeh team, I am excited to announce the release of version 0.9.1 of Bokeh, an interactive web plotting library for Python... and other languages!  

This release focused on extending Bokeh’s new callback system by adding more places where callbacks can be used, expanding and improving the new User’s Guide, exposing better ways to embed Bokeh plots and widgets into your own layouts, and providing validation error and warning feedback to diagnose problems.

Some of the highlights are:

* New callbacks options for hover, selection, and range updates
* Documentation for widgets and new callbacks in the User’s Guide
* Much more flexible embed.components that can embed multiple objects
* Implemented a validation framework to provide errors and warnings
* More than 30 smaller bugfixes
 
See the CHANGELOG for full details.

If you are using Anaconda/miniconda, you can install it with conda:

    conda install bokeh

or directly from our Binstar main channel with:

    conda install -c bokeh bokeh

Alternatively, you can also install it with pip:

    pip install bokeh

If you want to use Bokeh in standalone Javascript applications, BokehJS is available by CDN at:

* http://cdn.pydata.org/bokeh/release/bokeh-0.9.1.min.js
* http://cdn.pydata.org/bokeh/release/bokeh-0.9.1.min.css

Additionally, BokehJS is also installable with the Node Package Manager at https://www.npmjs.com/package/bokehjs

Issues, enhancement requests, and pull requests can be made on the Bokeh Github page: https://github.com/bokeh/bokeh

Questions can be directed to the Bokeh mailing list: bokeh@continuum.io

Cheers.
```

And you are done! The Release process is complete!