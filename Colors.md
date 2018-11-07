## Overview

This document describes how we use colors on our sites.

## Accessibility
Colors used for text provide sufficient contrast according WCAG 2.1 Level AA.

## Variable First Approach

In our projects you will be using Sass to manage your project. Colors will be provided by the designer. You should add a meaningful color name for each variable. The variable name will be specific to the color, but should a name that makes sense to the developers, you may be using a shade of blue that is lighter than the color `blue` but you can still name that variable `$blue`. We chose to name the variables after their color names to make it easier to use for designers and developers. In the case, a color completely changes, you will need to do a find and replace of the existing color, to the new color.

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
$blue-darkest: darket($blue, $color-lightest-ratio)
```

### Gray-scale

A gray-scale should be identified like the shades above. Gray-scale should should exist on every project. $white and $black variables should also be identified. Typically $white = #FFF and $black is a slightly lighter shade of #000.


