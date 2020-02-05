# Bokeh

[Bokeh](https://bokeh.org/) is an interactive visualization library for modern web browsers. It provides elegant, concise construction of versatile graphics, and affords high-performance interactivity over large or streaming datasets. Bokeh can help anyone who would like to quickly and easily make interactive plots, dashboards, and data applications.

## Getting Started

New contributors should look over the [Bokeh Documentation](https://docs.bokeh.org/en/latest/index.html), especially the [Developer's Guide](https://docs.bokeh.org/en/latest/docs/dev_guide.html), and be familiar with the basics of git and GitHub.

Before tackling a bigger idea, it is advised to start with some "good first issues" which can be found [here](https://github.com/bokeh/bokeh/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22).

You can reach out to the Bokeh core developers on the [Zulip stream for GSoC 2020](https://bokeh.zulipchat.com/#narrow/stream/221891-GSoC-2020) or [Development Category of the Project Discourse](https://discourse.bokeh.org/c/development).

## Expected benefits of working on Bokeh

Depending on the project selected, a GSOC participant can expect their skillset to grow in one or more areas of:

* TypeScript
* Data Visualization
* Async Programming
* Sphinx / ReStructured Text
* Team Collaboration
* WebGL

## Potential Mentors

The Bokeh project can take on one GSOC student in 2020, and available co-mentors are:

* Bryan Van de Ven (bryan@bokeh.org)
* Carolyn Hulsey (carolyn@bokeh.org)
* Mateusz Paprocki (mateusz@bokeh.org)
* Philipp Rudiger (philipp@bokeh.org)

## Project Ideas

### LaTeX / MathText Support

***level:** Advanced*

Currently, to have "math text" (i.e. equations and mathematical symbols), it is necessary to [create a custom extension](https://docs.bokeh.org/en/latest/docs/user_guide/extensions_gallery/latex.html#userguide-extensions-examples-latex). This is a high bar for the majority of users. The task is to integrate the third-party [MathJax](https://www.mathjax.org/) library directly with Bokeh, and provide user APIs that make it simple to have math content anywhere (e.g in plot titles, labels, legend items, axes, etc). Attention should be paid to using the [accessibility features of MathJax](http://docs.mathjax.org/en/latest/basic/accessibility.html) to provide the best user experience for all users. 

**Skills involved:** Intermediate-Advanced knowledge of Python and JavaScript

**Nice to have:** Experience working with APIs


### Interactive Tools and Events

***level:** Intermediate*

Bokeh offers a variety of interactive tools and events for panning/zooming, making selections, editing glyphs, etc. There are many useful additional ideas that have been suggested at various times that have not been implemented yet:

* Measurement tools (e.g. distance between points)
* Ability to put Bokeh plots inside Hover tooltips
* Clickable categories on categorical axes
* Hover tooltips for axes

The task is to implement several new tools and events, including creating new examples and documentation that demonstrate the new capabilities.

**Skills involved:** Beginner-Intermediate knowledge of Python and JavaScript; Familiarity with frontend technologies like HTML and CSS; Documentation


### Animations and Transitions

***level:** Intermediate*

This is the [oldest open issue](https://github.com/bokeh/bokeh/issues/128). The task is to afford a mechanism for users to specify some initial state (e.g. for positions of glyphs), and ending state (e.g. new positions), and a transfer function that can be used to smoothly, automatically move between the initial and ending states over some time interval. It should be straightforward to create a partial solution for Standalone HTML output. A more interesting challenge will be to ensure everything works reasonably and predictably in the case of Bokeh server applications. 

**Skills involved:** Intermediate-Advanced knowledge of Python and JavaScript


### Rich Previews for Docs

***level:** Intermediate*

The Bokeh Documentation (and other properties) could benefit from the addition of metadata such a [OpenGraph](https://ogp.me/) and [Structured Data](https://developers.google.com/search/docs/guides/intro-structured-data). Adding these would afford rich previews on many common social media sites, forums, and Google search results. The task is to first add metadata manually to small sites such as [bokeh.org](https://bokeh.org) and then develop Sphinx extensions to automate adding relevant metadata throughout the entire docs site [docs.bokeh.org](https://docs.bokeh.org).

**Skills involved:** Beginner-Intermediate knowledge of Python, JavaScript and HTML; A will to learn

**Nice to have:** Experience working with Sphinx.


### WebGL Rendering

***level:** Advanced*

By default, Bokeh renders to an HTML Canvas. There is limited support for WebGL rendering, but the original maintainer of that code has moved on to other projects, and as a result [many issues have accumulated](https://github.com/bokeh/bokeh/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+webgl). The task is to rework the Bokeh rendering pipeline to use WebGL throughout (possibly leveraging a higher level wrapper API such as [PixiJS](https://www.pixijs.com/)). The outcome will shrink the codebase (improving maintainability) while also providing improved rendering performance overall. 

**Skills involved:** Intermediate-Advanced knowledge of Python and JavaScript; Experience working with WebGL and high level APIs


### Busy / Done

***level:** Intermediate*

When a user interaction in a Bokeh server application triggers some long-running blocking operation (e.g. a complicated analysis or regression), there is not currently a built-in way to signal to the user that the application is "busy". Users have developed a variety of clever workarounds and hacks to display spinners or other indicators to users. The task is to improve Bokeh's UX by implementing events that signal `Busy` and `Done`. These events should trigger a reasonable default action on the front-end (e.g. displaying a busy spinner over the Bokeh content) as well as provide hooks for users to run their own `CustomJS` code to do whatever they want in these cases. 

**Skills involved:** Beginner-Intermediate knowlegde of Python, JavaScript, HTML and CSS


### \<Your Idea Here>

If you are already familiar with Bokeh, and have your own idea that you would like to pursue, we are also open to consider things outside this list. But in that case your proposal should be fleshed out to a significant degree (enough to estimate a rough work plan).
