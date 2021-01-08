# Guidelines

The ediarum Setup manual roughly follows the principles of [DITA](http://docs.oasis-open.org/dita/dita/v1.3/dita-v1.3-part3-all-inclusive.html) writing and of [technical writing](https://developers.google.com/tech-writing) in general.

Some aspects are especially relevant in our context. This page lists guidelines for these issues.

* [Information architecture](#information-architecture)
* [Linguistic Guidelines](#linguistic-guidelines)
* [Files and folders](#files-and-folders)
* [Screenshots and graphics](#screenshots-and-graphics)
  * [Default settings when creating screenshots](#default-settings-when-creating-screenshots)
  * [Graphics in the XML structure](#graphics-in-the-xml-structure)
* [git](#git)

## Information architecture

The manual is a task-oriented web help according to the [DITA Style Guide](https://www.oxygenxml.com/dita/styleguide/webhelp-feedback/) standards. At [TELOTA](https://www.bbaw.de/en/bbaw-digital/telota), we use the [Oxygen XML editor](https://www.oxygenxml.com) to write and publish the manual. But you can use any other XML editor and any other DITA publishing tool.

To make writing and contributing simple, we use only a subset of DITA elements. When you contribute to the manual, do not introduce additional elements. Have a look at the XML structure of one or two existing task topics first.

If you are new to DITA, we recommend the following information sources:
* https://www.data2type.de/xml-xslt-xslfo/dita/ (German)
* [Wikipedia entry on DITA](https://en.wikipedia.org/wiki/Darwin_Information_Typing_Architecture)
* [DITA Style Guide by Oxygen](https://www.oxygenxml.com/dita/styleguide/webhelp-feedback/)

## Linguistic guidelines

The following guidelines are easy to understand, but it takes some conscious effort and practice to actually consistently apply them in writing.

If you are new to technical writing, we recommend the following information source: https://developers.google.com/tech-writing

Linguistic guidelines:

* Use active voice
* Make clear who has done something or should do something.
* For instructions, use the imperative clause.
  * Write: "Open the xy.", „Öffnen Sie xy.“
  * Not: "Opening the xy." "xy öffnen."
* Do not use "Please", "Bitte".
  * Write: "Open the xy." "Öffnen Sie xy."
  * Not: "Please open the xy." "Öffnen Sie bitte xy."
* Avoid "glue text":  https://www.oxygenxml.com/dita/styleguide/webhelp-feedback/#Artefact/Language_and_Punctuation/c_Glue_Text.html
* [Guidelines for topic titles](https://www.oxygenxml.com/dita/styleguide/webhelp-feedback/#Artefact/Language_and_Punctuation/c_Writing_Meaningful_Titles.html)
* [Guidelines for paragraphs <p>](https://www.oxygenxml.com/dita/styleguide/webhelp-feedback/#Artefact/Language_and_Punctuation/c_Crafting_Paragraphs.html)

## Files and folders

The files and folders in our DITA project are structured for localization purposes. Additionally, the topics are named and structured in a way to ensure meaningful URLs in the automatically generated output. We considered the following guidelines for our file and folder management:

* Folder structure for localization:
  * https://blog.oxygenxml.com/topics/translating_your_dita_project.html
  * https://ditatranslation.com/articles/organize_files.html
* [Guidelines file names](https://www.oxygenxml.com/dita/styleguide/webhelp-feedback/#Artefact/Language_and_Punctuation/c_Crafting_Paragraphs.html)
* [Guidelines folder structure](https://www.oxygenxml.com/dita/styleguide/webhelp-feedback/#Artefact/Documentation_Process/c_File_and_Folder_Structure.html)

## Screenshots and graphics

We recommend the following tips for graphics in DITA: https://joepairman.com/posts/roadmap-for-adaptive-graphics

Our guidelines for graphics in the ediarum Setup manual:

* Preferred formats: svg, png
  * From the [DITA Style Guide](https://www.oxygenxml.com/dita/styleguide/webhelp-feedback/Artefact/Graphics_and_Figures/c_Image_File_Types.html): Unless you have specific reasons for choosing other formats, you should use SVG for line drawings and diagrams. Likewise, for photographs, use JPG with zero or low compression, particularly if you will be publishing to print formats. For other purposes, you should prefer PNG. If your publishing process does not support SVG, you may have to use PNG instead. However, a better approach is to use a publishing process which supports SVG. 
* Before editing a screenshot (e.g. to highlight an area), save the original screenshot in the ../images/img_prep folder.
  * This is for easier maintenance: Some screenshot require much preparational effort (e.g. for setting up the infrastructure and the required software settings). You will want to save yourself the time when you need to re-edit the screenshot in the future. 
* For highligting areas in screenshots, use red (e00000) rectangles, 4px width
* Graphic file names: Use the name of the software component as first part of the name. E.g.: oxygen_DB-verbindung.png
* Responsive design: Readers will often look at both the manual and their eXist or Oxygen application on one screen. A narrow window (e.g. left half of the screen) must display the complete graphic and instructional text in a meaningful manner.

### Default settings when creating screenshots

When creating screenshots, use the following settings and default values:

* eXist db:
  * Use a db instance with the default Apps. No additional Apps.
  * Do not include the URL in the screenshot.
* Oxygen Author:
  * Version 19 oder 20
  * for the German Setup manual (DE): German GUI
  * for the Spanish manual (ES): English GUI (Oxygen does not provide a Spanish GUI)

Default values for the Oxygen setup in the German Setup manual:

* *MeineEdition*: Name für Projekte, Framework, etc.
  * Framework: ediarum.meineEdition.framework
  * Arbeitsordner: frameworks

### Graphics in the XML structure

We recommend the following guidelines:

* From the [DITA Style Guide](https://www.oxygenxml.com/dita/styleguide/webhelp-feedback/Artefact/Graphics_and_Figures/c_Figures_or_Images.html): Although images can be placed in a DITA topic as image elements without a surrounding figure element, figures are generally the best way to structure graphics and other illustrations. The exception is for simple inline images (that is, images that are part of the flow of the text), where an independent image element should be used.
* Screenshot for a <step> (in task topics): step/info/fig/image Note: If the publication output contains a label for <info>, then using step/info/fig/image ist not the ideal way. But as of writing this, we stick to this practice.
  * An alternative approach could be the following: <stepxmp> (stepexample). See [DITA Style Guide](https://www.oxygenxml.com/dita/styleguide/webhelp-feedback/Artefact/Syntax_and_Markup/c_Images_within_Steps.html)

## git

If you use git as your tool for versioning and collaborative work, be aware that files are not locked during editing. Commit and merge frequently. Talk to your colleagues.