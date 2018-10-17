Here are descriptions of the purposes and public interfaces of the modules in the class.

**Contents**
1. [Utility](#utility)
   1. [Scratch Variables](#scratch-variables)
2. [Font Size](#font-size)
   1. [Designer Utilities](#designer-utilities)
   2. [The Object Type “fontsize”](#the-object-type-fontsize)
   3. [The Template “standard” (Object Type “fontsize”)](#the-template-standard-object-type-fontsize)
3. [Page Layout](#page-layout)

## Utility

This provides some basic things like scratch variables and general-use functions.

### Scratch Variables

While the [l3kernel](https://github.com/latex3/latex3/tree/master/l3kernel) provides some scratch variables for general use, it is prudent to define some specifically for use by the class code.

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


## Font Size

This module defines some variables and a template for font size commands.

### Designer Utilities

**Values**
- `\NormalPointSize` Provides the document point size as a dimension expression.
- `\NormalBaselineScale` Provides the document baseline scale factor as a decimal expression.

**Functions**
- `\ScaleToNearestPoint {<dim>} {<factor>}` Scales `<dim>` by `<factor>` then rounds the result to the nearest TeX point. The following similar functions are also provided:
  - `\ScaleToNearestHalfPoint {<dim>} {<factor>}`
  - `\ScaleToNearestQuarterPoint {<dim>} {<factor>}`
  - `\ScaleToNearestEighthPoint {<dim>} {<factor>}`
  - `\ScaleToNearestTenthPoint {<dim>} {<factor>}`
  - `\ScaleToNearestHundredthPoint {<dim>} {<factor>}`

### The Object Type “fontsize”

**Args:** none

**Semantics:** Changes the font size and related parameters for the rest of the current group.

### The Template “standard” (Object Type “fontsize”)

**Attributes:**
- point-size (length)
- baseline-scale (real)
- change-display-skips (boolean)
- above-display-skip (skip)
- above-display-short-skip (skip)
- below-display-skip (skip)
- below-display-short-skip (skip)


## Page Layout

This module defines some variables and template for page layout.