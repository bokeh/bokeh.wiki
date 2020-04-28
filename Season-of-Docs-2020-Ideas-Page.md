# Bokeh

[Bokeh](https://bokeh.org/) is an interactive visualization library for modern web browsers. It provides elegant, concise construction of versatile graphics, and affords high-performance interactivity over large or streaming datasets. Bokeh can help anyone who would like to quickly and easily make interactive plots, dashboards, and data applications.

## Season of Docs

[Season of Docs](https://developers.google.com/season-of-docs) is a program by Google to foster collaboration between technical writers and open source projects. Writers work closely with mentors and community members on documentation projects, for a period of ~3 months. See the full timeline [here](https://developers.google.com/season-of-docs/docs/timeline).

Make sure to go through the [technical writer guide](https://developers.google.com/season-of-docs/docs/tech-writer-guide) and [check your eligibility](https://developers.google.com/season-of-docs/docs/tech-writer-guide#eligibility_to_participate_in) before proceeding.

## Getting Started

New contributors should look over the [Bokeh Documentation](https://docs.bokeh.org/en/latest/index.html), especially the [Documentation](https://docs.bokeh.org/en/latest/docs/dev_guide/documentation.html#devguide-documentation) section of the [Developer's Guide](https://docs.bokeh.org/en/latest/docs/dev_guide.html), and be familiar with the basics of git and GitHub.

Before tackling a bigger idea, it is advised to start with some "good first issues" which can be found [here](https://github.com/bokeh/bokeh/issues?q=is%3Aopen+label%3A%22good+first+issue%22+label%3A%22tag%3A+component%3A+docs%22).

### Application Steps

1. Explore the [Bokeh documentation](https://docs.bokeh.org/en/latest/), work on small issues and discuss your project idea with the mentors.
2. Read the [Season of Docs guide on creating an application](https://developers.google.com/season-of-docs/docs/tech-writer-application-hints).
3. [Create an issue](https://github.com/bokeh/bokeh/issues/new/choose) on [bokeh/bokeh](https://github.com/bokeh/bokeh) repository with your proposal.
4. Ask for and incorporate your mentors' feedback.
5. Submit the application form on the [Season of Docs website](https://developers.google.com/season-of-docs/docs/tech-writer-guide#technical_writer_application_phase).

### Contact

You can reach out to the Bokeh core developers on the [Slack channel for Season of Docs 2020](https://slack-invite.bokeh.org/) or [Development Category of the Project Discourse](https://discourse.bokeh.org/c/development).

### Admins and Mentors

The Bokeh project can work with one technical writer in 2020. The admins and mentors for this round are:

* Bryan Van de Ven (bryan@bokeh.org)
* Pavithra Eswaramoorthy (pavithraes@bokeh.org)

## Project Ideas

The following ideas are flexible. The final project may be a combination of one or more of these ideas. Applicants are encouraged to work with the mentors to create a custom project that best suits them.

### Review and Improve Property Help Strings

***level:** Intermediate*

***category:** Technical Writing*

Bokeh is comprised of many [Model objects](https://docs.bokeh.org/en/latest/docs/dev_guide/models.html?highlight=model%20objects) which collectively define hundreds of typed property fields. Some properties have very good help strings, but many only have very brief or cursory descriptions. The task is to perform a full review and expand/improve the strings wherever necessary.

### Audit for Accessibility

***level:** Intermediate*

***category:** UX Research*

Bokeh web properties have not been reviewed for accessibility. The task is to evaluate the properties and to suggest areas and ways to improve. For example, we could find a way to allow creators to add a top-level description to a plot that a screen reader could find.

### Review the Information Architecture of the documentation

***level:** Intermediate*

***category:** UX Research*

The [Bokeh documentation site](https://docs.bokeh.org/en/latest/index.html) is large and has grown organically over time. The overall information architecture of the docs has never been reviewed. The task is to asses the IA, implement changes that can be done immediately and create issues with update plans for changes that may require deprecations/longer cycles.

### Improve Cross-Referencing of Docs

***level:** Beginner*

***category:** UX Research*

The [Bokeh documentation](https://docs.bokeh.org/en/latest/index.html) can be improved to have extensive cross-referencing to help link [gallery examples](https://docs.bokeh.org/en/latest/docs/gallery.html), [reference docs](https://docs.bokeh.org/en/latest/docs/reference.html), and the narrative [user guide](https://docs.bokeh.org/en/latest/docs/user_guide.html) together.

### Expand and Organize the Gallery

***level:** Beginner*

***category:** Reorganizing documentation*

Bokeh publishes a [gallery of examples](https://docs.bokeh.org/en/latest/docs/gallery.html) to serve as a quick visual index into capabilities and to provide immediate access to sample code for users to get started. The Gallery would benefit from re-organization and expansion of content as well as improvements to the layout and presentation. The task is to implement content changes and to suggest a process for the structural changes.

### Rich Previews for Docs

***level:** Intermediate*

***category:** New Feature*

The [Bokeh Documentation](https://docs.bokeh.org/en/latest/index.html) (and other properties) could benefit from the addition of metadata such a [Open Graph](https://ogp.me/) and Structured Data. Adding these would afford rich previews on many common social media sites, forums, and Google search results. The task is to first add metadata manually to small sites such as [bokeh.org](https://bokeh.org/) and then develop Sphinx extensions to automate adding relevant metadata throughout the entire docs site docs.

### \<Your Idea Here>

If you are already familiar with Bokeh, and have your own idea that you would like to pursue, we are also open to consider things outside this list. But in that case your proposal should be fleshed out to a significant degree (enough to estimate a rough work plan).
