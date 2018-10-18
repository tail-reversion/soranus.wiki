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