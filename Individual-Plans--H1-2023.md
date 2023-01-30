This page is a place for **@bokeh/core** to collect high-level thoughts and informal plans for things they expect or hope to be able to work on in the next ~6 months. 

## Bryan 

### Vectorized annotations

There is historical design cruft around the division between some glyphs and some annotations. I would like to achieve *as a group*, a consistent plan forward that will clear up the current situation (with any necessary deprecations), as well as guide future work when new drawing features are to be added. A specific outcome is to clearly enunciate questions like:

* what are firm technical differences between glyphs and annotations 
* what features and APIs should all annotations support (are there sub-categories?)
* what are consistent naming conventions we can adopt now and carry into future work

Keeping in mind that sometimes things may fall into *both* categories, e.g. we may want a `Text` glyph, and also a vectorized `Labels` (since the term "label" has widespread significance and meaning within the dataviz world). They should share as much implementation as possible, but also clearly demonstrate the conceptual intentions behind "glyph" and "annotation" individually. 

This work is primarily planning and discussion, but eventually someone(s) will do work around the glyhp and annotations modules of both Bokeh and BokehJS.

### Documentation improvements

* revamp example handling

  I think we will want to go back to having a custom parser for `.py` files. Now that examples have been consolidated under `examples` we can point the custom parser there, and have it pre-process all the files up front. This will allow us to have better control over caching, etc. and to avoid re-evaluating examples unnecessarily. 

  We may also want to explore options like switching to JSON embeds rather than relying on old and complicated `autoload_static` so much. 

* speed up docs build

  Our docs currently take very long to build. The examples work described above may help improve things, but is probably not the entire story. 

* auto API linking

  Example code in our docs should auto-link

  There are some existing tools that almost work out of the box, at least for functions and classes, etc. But realistically we would like auto-links to our model properties as well. This may necessitate developing a custom Sphinx extension yet again. 

Any work should be mostly confined to `bokeh.sphinxext` and `docs/bokeh` in the main repo. However, it is possible we may want to add hooks into the model system to facilitate API auto linking. 

### Demo site deployment automation 

The demo site was recently re-built using terraform. A full infrastructure tear-down and setup using terraform requires highly elevated AWS credentials. However, the current overall infrastructure really should not need to change at this point. Instead, it should be possible to simply swap out new containers for new Bokeh versions into the existing infrastructure. For this smaller task, a well-scoped set of minimal credentials can be determined and automation set up so that anyone can kick off to update the site when needed. 

Any work should be confined to https://github.com/bokeh/demo.bokeh.org and AWS and I do not anticipate any impact for any work ongoing in the main repo. 

### Testing improvements

* Integration tests 

  Our integration tests are currently disabled due to flakiness. Some level of full end-to-end cross-runtime testing capability needs to be restored. 

* Notebook tests
  
   We are ten years overdue for having any automated testing that actually exercises real notebooks. It's not clear what the best approach is, so some exploration and discussion will be necessary. 

I would expect work to be mostly contained under `bokeh/tests` and `.github/workflows` 
