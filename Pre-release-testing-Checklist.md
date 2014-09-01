1. Create a devel build and upload to binstar: `./build_and_upload.sh` script on bokeh repo.

2. Installation in **OSX**, **Linux** and **Win**:
    * **conda**: `conda install -c bokeh/channel/dev bokeh`
    * **pip**: `pip install --pre -i https://pypi.binstar.org/bokeh/channel/dev/simple bokeh --extra-index-url https://pypi.python.org/simple/`
    * **source**: go to https://binstar.org/bokeh/bokeh/files, download the tar.gz archive, unpack it, cd into the distribution root directory and run `python setup.py install`.

3. Update in **OSX**, **Linux** and **Win**:
    * **conda**: `conda install bokeh` and then `conda update -c bokeh/channel/dev bokeh` 
    * **pip**: `pip install bokeh` and then `pip install --upgrade --pre -i https://pypi.binstar.org/bokeh/channel/dev/simple bokeh --extra-index-url https://pypi.python.org/simple/`

4. Documentation: 
    Check if documentation is up-to-date with new features, whether enough examples are provided and whether       old ones can be erased or simplified.
   This includes:
   - Docstrings
   - Site docs: http://bokeh.pydata.org/
   - Tutorials: http://bokeh.pydata.org/tutorial/index.html
   - Gallery: http://bokeh.pydata.org/docs/gallery.html

   You can easily build the site with `make clean all` and see it with `make serve` 

5. Test examples on **Chromium**, **Firefox** and **Safari**:

**Note**: test not only plot/chart/app/site generation but also interactivity.

    **Apps**:
    * examples/app/slider_applet
    * examples/app/stocks_applet

    **Embed**:
    * examples/embed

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