Welcome to the **Business Integrations** wiki for the fork of the Devworx.CodePrettify repo.

Our customisations for this repo are included in the BI\public branch.

When using third-party modules in Orchard we usually base them on a newly scaffolded project, rather than relying on project artefacts that might have evolved from previous versions. Therefore there will be changes to some of the core project files (.csprog, .gitgnore, web.config etc). We also modify display names of modules/features to enhance our ease-of-use within our client sites.

This project was built using an OrchardCMS 1.10.2 scaffold.

We also apply our own ReSharper code clean-up process to rationalise code styles and formatting (according to our own preferences). This process includes, but is not limited to: removing unused usings and references, reordering class members, applying C#6+ code styles, adding small number of #regions around certain code blocks, applying naming conventions etc etc.

## Public Releases:
1) Contains minor changes to some .css files where some invalid hex was being used, and ReSharper complained about invalid/redundant styles etc.