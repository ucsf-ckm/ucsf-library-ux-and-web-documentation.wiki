As of April 2023, the UX Team will be maintaining the staff org chart. Any updates will be based on requests from LLT.

## Background

[Created components](https://www.youtube.com/watch?v=k8y9SRPB78Q&list=PLXDU_eVOJTx5LSjOmeBYMuvaa4UayfMe4&index=9) in Figma for each type of staff box. This means **any future changes to color or type can be made at the component library level** and will update anywhere the components have been used.

Published those components to a team library (requires prof team) to make them usable across projects. See [documentation](https://help.figma.com/hc/en-us/articles/1500004290841) and video [Create a shareable team library.](https://youtu.be/79T8Q6OBmRk)
- min 1:30 shows how to publish a new library
- min 2:25 when you create a new document, choose which libraries to turn on, those components then become available in that doc

![figma libraries](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/figma-libraries.png)

### Colors
Learning #14828C

Technology #007242

Archives #443E8C

Marketing #0F388A

Administration #6C247C

### The org chart
The actual chart is built in FigJam using its chart connectors with the Figma components

## How to use
- Add components as needed to build out the org chart in FigJam following steps at [Use stickers and libraries in FigJam](https://help.figma.com/hc/en-us/articles/1500004290841)
- Replace text with actual names and titles to each component added to page
- NOTE: drag from the library each time -- don't drag in just one and duplicate
![figjam more](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/figjam-more.png)

### Making changes
- If any changes need to be made in future to the color, size, font, etc. it can be done in the library within Figma
- Must then republish the change
- Go back to the org chart in FigJam and update and the changes will sync!
![figjam component update](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/figjam-component-update.png)


### Save as PDF
- In Figjam, Main Menu > File > Export as…
- Rename to ucsf-library-org-chart.pdf so it will supercede the last version in [UCSF Box](https://ucsf.app.box.com/file/1266540419052?s=y0s8inic94yjracvfmw2e5k9zmoo3im1) That file is linked from the [staff directory page](https://www.library.ucsf.edu/about/staff/).

### Accessibility

**NOTE: These steps are probably not complete -- the process is confusing, and an org chart is fundamentally challenging.**

Use Acrobat Pro to [fix for basic accessibility](https://helpx.adobe.com/acrobat/using/create-verify-pdf-accessibility.html?trackingid=KACNN#PrimeLang) and [use tags to add an H1](https://helpx.adobe.com/acrobat/using/editing-document-structure-content-tags.html)

#### Add title
- file > Document Properties > Description tab > Title field (e.g. UCSF Library Staff Organizational Chart)
- Initial View tab > Window Options > Show > Document title
- OK to save

#### Set language
Choose File > Properties > Advanced and then select a language from the drop-down list in the Reading Options section.

#### Add H1 to structure
- Choose View > Show/Hide > Side Panels > Accessibility Tags
- Right-click on Tags and choose New Tag
- Choose Type: Heading Level 1 and add the title

#### Set alt text
Choose set alternate text from the Accessibility sidebar

#### Save
File > Save as to make a new copy with the fixes


