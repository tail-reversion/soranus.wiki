Here are descriptions of the purposes and public interfaces of the modules in the class. The class modules often make use of templates such that there should only be _one_ template, but many instances. In these cases, thin wrapper commands will abstract over the underlying object and template, for the sake of clarity at the document designer level.

**Contents**
1. [Utility](#utility)
2. [Document Parameters](#document-parameters)
3. [Class Options](#class-options)
4. [Font Size](#font-size)
5. [Page Layout](#page-layout)

## Utility

This provides some basic things like scratch variables and general-use functions.

### Scratch Variables

While the [l3kernel](https://github.com/latex3/latex3/tree/master/l3kernel) provides some scratch variables for general use, it is prudent to define some specifically for use by the class code. It may be overkill to define so many, but this is a class and will include the functionality of several packages.

- Token List
  1. `\l_soranus_tmpa_tl`
  2. `\l_soranus_tmpb_tl`
- String
  1. `\l_soranus_tmpa_str`
  2. `\l_soranus_tmpb_str`
- Sequence
  1. `\l_soranus_tmpa_seq`
  2. `\l_soranus_tmpb_seq`
- Integer
  1. `\l_soranus_tmpa_int`
  2. `\l_soranus_tmpb_int`
- Boolean
  1. `\l_soranus_tmpa_bool`
  2. `\l_soranus_tmpb_bool`
- Dimension
  1. `\l_soranus_tmpa_dim`
  2. `\l_soranus_tmpb_dim`
- Skips
  1. `\l_soranus_tmpa_skip`
  2. `\l_soranus_tmpb_skip`
- Floating Point
  1. `\l_soranus_tmpa_fp`
  2. `\l_soranus_tmpb_fp`
- Box
  1. `\l_soranus_tmpa_box`
  2. `\l_soranus_tmpb_box`


### Functions

`\ScaleToNearestPoint {<dim>} {<factor>}` <br>
Scales `<dim>` by `<factor>` then rounds the result to the nearest TeX point. This function is fully-expandable. The following similar functions are also provided:
- `\ScaleToNearestHalfPoint {<dim>} {<factor>}`
- `\ScaleToNearestQuarterPoint {<dim>} {<factor>}`
- `\ScaleToNearestEighthPoint {<dim>} {<factor>}`
- `\ScaleToNearestTenthPoint {<dim>} {<factor>}`
- `\ScaleToNearestHundredthPoint {<dim>} {<factor>}`



## Document Parameters
This module defines the key parameters that are global to the document (_i.e._ paper dimension, normal font size, _&c._).

### Designer Utilities

**Values:**

`\NormalPointSize` <br>
Provides the document point size as a dimension expression.

`\NormalBaselineScale` <br>
Provides the document baseline scale factor as a decimal expression.



## Class Options

This module provides the class options and a more advanced interface for document designers.

### Options

`paper = <paper type>` <br>
Sets the paper dimensions according to a standard paper size. Supported are:
- `a2`–`a6`
- `b2`–`b6`
- `c2`–`c6`
- `din-d2`–`din-d6`
- `jis-b2`–`jis-b6`
- `{,half-,government-}letter`
- `{,junior-,government-}legal`
- `tabloid`
- `ledger`
- `broadsheet`

`point-size = <point size>` <br>
Sets the normal point (font) size. _Any_ size is valid and will work, unless you insist on using a non-scalable font.

`landscape` <br>
Sets the document to landscape orientation.

`two-side` <br>
Sets the document to two-sided printing.


### Designer Interface

`\DocumentSetup {<options>}` <br>
Sets the basic document parameters. This a more advanced version of the class options.

`paper-width = <dimension>` <br>
`paper-height = <dimension>` <br>
Sets the width and height of the paper.

`paper = <paper type>` <br>
Set the paper dimensions as in the class options.

`page-width = <dimension>` <br>
`page-height = <dimension>` <br>
Sets the width and height of the page. Use this if the document is to be trimmed down from a larger piece of paper.

`edge-trim = <dimension>` <br>
`top-trim = <dimension>` <br>
Sets the amount to be trimmed from the (fore) edge and top of the paper.

`binding-offset = <dimension>` <br>
Sets the allowance made for binding in the spine.

`point-size = <dimension>` <br>
`baseline-scale = <real number>` <br>
Sets the normal font size and the factor by which the distance between two consecutive baselines is calculated, relative to the `point-size`.

`no-trim = true|false` <br>
When true, the page size will automatically be set to the paper size, and any trims provided will be ignored. If no value is provided, true is used.

`landscape = true|false` <br>
When true, the paper dimensions will be swapped. If no value is provided, true is used.

`two-side = true|false` <br>
When true, the document will be set for two-sided printing. If no value is provided, true is used.



## Font Size

This module defines some variables and a template for font size commands.


### Font Size Interface

**Attributes:**
- point-size (length, 10pt) <br>
The size of text.
- baseline-scale (real, 1.2) <br>
The factor by which the point-size will be scaled to determine the distance between the baselines of two consecutive lines in a paragraph.
- change-display-skips (boolean, false) <br>
If true, the display skips will be set, otherwise, the given display skip values will be ignored.
- above-display-skip (skip, 0pt)
- above-display-short-skip (skip, 0pt)
- below-display-skip (skip, 0pt)
- below-display-short-skip (skip, 0pt)

**Designer Commands:**

`\DeclareFontSize {<name>} {<attributes>}` <br>
Defines a font size, `<name>`, having the given `<attributes>`.

`\EditFontSize {<name>} {<attributes>}` <br>
Updates the existing font size, `<name>`, with the given `<attributes>`.

`\UseFontSize {<name>}` <br>
Invokes the font size, `<name>`.



## Page Layout

This module defines some variables and template for page layout.

### Page Layout Interface

**Attributes:**
- text-width (length, 30pc) <br>
The width of the text area.
- text-height (length, 50pc) <br>
The height of the text area.
- two-column (boolean, false) <br>
If true, a two-column format will fill the text area, using the column attributes. If false, a single column will fill the width of the text area, and the column attributes will be ignored.
- column-sep (length, 1pc) <br>
The horizontal distance between the columns of text.
- column-rule-width (length, 0.4pt) <br>
The width of the vertical rule between the two columns.
- margin-par-width (length, 5pc) <br>
The width of margin notes.
- margin-par-sep (length, 1pc) <br>
The horizontal distance between the edge of the text area and margin notes.
- margin-par-push (length, 5pt) <br>
The vertical distance added between two margin notes that are two close.
- spine-margin (length, 1in) <br>
The horizontal distance from the inner edge of the paper.
- top-margin (length, 1in) <br>
The vertical distance from the top of the paper.
- header-height (length, 1pc) <br>
The height of the header.
- header-sep (length, 1pc) <br>
The vertical distance between the top of the text area and the bottom of the header.
- footer-height (length, 1pc) <br>
The height of the footer.
- footer-sep (length, 1pc) <br>
The vertical distance between the bottom of the text area and the top of the header.

**Designer Commands:**

`\DeclarePageLayout {<name>} {<attributes>}` <br>
Defines a page layout, `<name>`, having the given `<attributes>`.

`\EditPageLayout {<name>} {<attributes>}` <br>
Updates the existing page layout, `<name>`, with the given `<attributes>`.

`\UsePageLayout {<name>}` <br>
Invokes the page layout, `<name>`.