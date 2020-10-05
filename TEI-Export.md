# TEI Export 
The [TEI XML](https://tei-c.org/) Export feature of EBL creates a TEI XML [P5](https://tei-c.org/guidelines/p5/) compatible .xml file that can be downloaded from any fragment page.

## Structure
The general structure of the XML contains a `<teiHeader>` as well as a `<text>` and contained `<body>` section.

### `<teiHeader>` 
contains relevant meta-information such as the fragment's title `<title>`containing the fragment number, a publication statement `<publicationStmt>` containing the location/collection in which the fragment is published as well as a brief source description `<sourceDesc>`  that contains a description of the source (the original fragment) from which the downloaded digital text is derived. 

### `<body>`
contains the fragment's text split into line groups `<lg>` that contain lines `<line>` which contain the respective words `<w>`.
The line groups group the fragment's line into segments defined by structural notes `<note>` (@-lines) that are shown (if available) at the beginning of the line group they define. Notes about the fragment's state ($-lines) are also presented as notes `<note>` within their respective line groups. A general note about the fragment is if available presented after the last line group as `<note>`.

### `<line>` and `<w>`
Lines <line> are additionally numbered with a line-number that is contained in their `attribute n`. A line-number contains the fragment number followed by a "." and the respective line number. If available the word `<w>` will contain its respective lemmata in the `lemma attribute`.
