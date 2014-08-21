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
   - Tutorials http://bokeh.pydata.org/tutorial
   - Written information on the site http://bokeh.pydata.org/ 


5. Test examples on **Chromium**, **Firefox** and **Safari**:

**Note**: test not only plot/chart/app/site generation but also interactivity.

    **Apps**:
    * examples/app/downloads
    * examples/app/slider_applet
    * examples/app/stocks_applet

    **Embed**:
    * examples/embed

    **High level API and MPL-based compatibility**:
    * examples/charts
    * examples/ggplot
    * examples/mpl	
    * examples/pandas
    * examples/seaborn

    **Medium level API**:
    * examples/plotting/file
    * examples/plotting/server
    * examples/plotting/notebook

    **Low level API**:
    * examples/glyphs

    **Notebooks publishing**:
    * nbconversion/nbviewer

    **Site**:
    * http://bokeh.pydata.org/
    * http://bokeh.pydata.org/docs/gallery.html
    * http://bokeh.pydata.org/tutorial/index.html