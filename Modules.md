Here are descriptions of the purposes and public interfaces of the modules in the class. The class modules often make use of templates such that there should only be _one_ template, but many instances. In these cases, thin wrapper commands will abstract over the underlying object and template, for the sake of clarity at the document designer level.

**Contents**
1. [Utility](#utility)
2. [Font Size](#font-size)
3. [Page Layout](#page-layout)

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

- `\ScaleToNearestPoint {<dim>} {<factor>}` Scales `<dim>` by `<factor>` then rounds the result to the nearest TeX point. The following similar functions are also provided:
  - `\ScaleToNearestHalfPoint {<dim>} {<factor>}`
  - `\ScaleToNearestQuarterPoint {<dim>} {<factor>}`
  - `\ScaleToNearestEighthPoint {<dim>} {<factor>}`
  - `\ScaleToNearestTenthPoint {<dim>} {<factor>}`
  - `\ScaleToNearestHundredthPoint {<dim>} {<factor>}`


## Font Size

This module defines some variables and a template for font size commands.

### Designer Utilities

**Values**
- `\NormalPointSize` Provides the document point size as a dimension expression.
- `\NormalBaselineScale` Provides the document baseline scale factor as a decimal expression.

### The Object Type “fontsize”

**Args:** none

**Semantics:** Changes the font size and related parameters for the remainder of the current group.

### The Template “standard” (Object Type “fontsize”)

**Attributes:**
- point-size (length, 10pt) The size of text.
- baseline-scale (real, 1.2) The factor by which the point-size will be scaled to determine the distance between the baselines of two consecutive lines in a paragraph.
- change-display-skips (boolean, false) If true, the display skips will be set, otherwise, the given display skip values will be ignored.
- above-display-skip (skip, 0pt)
- above-display-short-skip (skip, 0pt)
- below-display-skip (skip, 0pt)
- below-display-short-skip (skip, 0pt)

### Preferred Designer Interface for Font Sizes

- `\DeclareFontSize {<name>} {<attributes>}` Defines a font size, `<name>`, having the given `<attributes>`.
- `\EditFontSize {<name>} {<attributes>}` Updates the existing font size, `<name>`, with the given `<attributes>`.
- `\UseFontSize {<name>}` Invokes the font size, `<name>`.


## Page Layout

This module defines some variables and template for page layout.