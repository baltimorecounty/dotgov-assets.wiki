## Overview

This document describes how we use colors on our sites.

## Accessibility
Colors used for text must provide sufficient contrast according WCAG 2.1 Level AA. Iconography is not required to meet this minimum as long as it's accompanied by a text label that meeting WCAG 2.1 AA.

## Variable First Approach

You will use Sass to manage your project. Color values will be provided by the designer and you should add a meaningful color name for each variable. The variable name will be specific to the color and should be a name that makes sense to others. For example, you may be using a shade of blue that is lighter than the color `blue` but you can still name that variable `$blue`.

We chose to name the variables after their color names to make it easier to use for designers and developers. In the case that a color completely changes, the variable name will need to be changed too. You will need to perform a find and replace to change the existing color to the new color.

**Example**
```sass
$blue: #9999ff;
```

### Shades
For a given color, 5 shades should be available. You will specify the ratio (percentage) of how dark or light you want each shade to be. The color identified by the designer should always be the variable name without a suffix.

**Example**
```sass
$blue: #9999ff; /* Color Identified by the Designer */
$blue-light: lighten($blue, $color-lightest-ratio)
$blue-lightest: lighten($blue, $color-lightest-ratio)
$blue-dark: darken($blue, $color-lightest-ratio)
$blue-darkest: darken($blue, $color-lightest-ratio)
```

### Grayscale

A grayscale should be identified like the shades above and must exist on every project. $white and $black variables should also be identified. Typically $white = #FFF and $black is a slightly lighter shade of #000.


