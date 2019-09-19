## Overview

This guide provides the Dos and Dont's for development at Baltimore County.

## Ideals

- Document first, build second.
- Start small. (See [atomic design](http://bradfrost.com/blog/post/atomic-web-design/).)
- Code should always be readable.

## Bundling

We will be using [webpack](https://webpack.js.org/) for bundling.

## JavaScript

### Ideals

- Start with Vanilla JS.
- Always minify production code.
- Follow [airbnb style guide](https://github.com/airbnb/javascript).
- Use es6, then transpile.
- Prefer React for widgets/applications.
- At this time we are not using type checking. We [proptypes](https://www.npmjs.com/package/prop-types) in our react apps and are open to the idea in the future.

### Organization

There are four distinct types of JavaScript files we will have on our sites. This section describes how to organize those files.

#### Site Specific

A **site **specific JavaScript file is something that will be used on every page of the site. An example of this, would be the logic for a Navigation Driven by a Hamburger Menu. These scripts must live in the main assets project associated with the website you are working on.

Your Project Structure for **Site **Specific will be:

```
- js
  - site-specific
    - script-1.js
    - script-2.js
    - script-3.js
```

When building your project the files should be combined and minified into a single file and follow the following name format:

`{siteNamespace}-site-master.min.js`

#### Template Specific

A **template** specific JavaScript file is something that will be used on a template. This is the least preferred type of script, as we hope to limit the number of templates for ease of maintenance. In the case that you need this, be sure to verify the web team that this script is need at the template level. These scripts must live in the main assets project associated with the website you are working on.

Your Project Structure for **Template** Specific will be:

```
- js
  - template-specific
    - script-1.js
    - script-2.js
    - script-3.js
```

When building your project the files should be combined and minified into a single file and follow the following name format:

`{siteNamespace}-template-master.min.js`

#### Page Specific

A **page** specific JavaScript file is something that will on a single page of the site. **Page** specific scripts are similar to app / widget scripts, but are usually small and interact with elements of the page, that we would not have control over in our scripts. **TODO: I think we want to store these in their own repo.** They should be able to be released independent of the main assets project.

Your Project Structure for **Page** Specific will be:

```
- js
  - page-specific
    - script-1.js
    - script-2.js
    - script-3.js
```

When building your project the files should be combined and minified into a single file and follow the following name format:

`{siteNamespace}-{page-description}.min.js`


#### App / Widget

There isn't much explanation required here. Apps and Widgets should be included in their own git repository and must be able to be released independent of the main assets project. In order to develop Applications and Widgets follow our guidelines found [here](Application-and-Widget-Design-Guidelines)

#### Shared Javascript

Sometimes there is some code that isn't specific to a site or app. We have a utitlies (TODO: create this) project for that. Using es6 you can import whatever you need into your application from there. If it doesn't exist. Please contribute to the project.

## Sass / CSS

### Ideals

- Prefer variables.
- Margins, padding and typography should follow a consistent pattern.
- Use normalized styles for base (TODO: better describe this).

### Namespacing

TODO: add something here about being consistent and overriding general components.

#### General Components

When creating something that could be used on multiples sites add `bc_` prefix to your css class name.

**Example**: 

```scss
.bc_btn {
  padding: 5px;
}

.bc_btn-default {
  background: $gray;
}
```

```html
<button class="bc_btn bc_btn-default">Click Me!</button>
```

#### Site / App Specific Components

When creating something that could be used on single site or app add a namespace that makes sense and corresponds to the name of your app. In the example below we are using `dg_` for dotgov.

**Example**: 

```scss
.dg_btn-default {
  background: $gold;
}
```

```html
<button class="bc_btn bc_btn-default dg_btn-default">Click Me!</button>
```

### Branding and Colors

Design team should specify a set number of base colors. Developers will then generate the following variables based on the colors, for example:

- $primary-color-lightest
- $primary-color-light
- $primary-color
- $primary-color-dark
- $primary-color-darkest

Note: TODO: add something about grayscale and setting a base gray color. White will always be "white"

### Icons

We are fortunate enough to have a Pro Licence of [Font Awesome](https://fontawesome.com/). We include this via a script tag, which the design team or the front end team can provide.

### Margins and Padding

To our best abilities we try to control spacing with variables. Margin and padding should both work of the same base unit. It most cases we use `5px` as our base unit.

### Typography

We use [Google Fonts](https://fonts.google.com/) or a [websafe](https://www.w3schools.com/cssref/css_websafe_fonts.asp) fonts on our website. At most we like to include two different fonts on the site, typically one for headings and one for body text. If we use more, it has to be approved by design and typically developers will not be required to determine which font to use.

### Organization

We use a combination of the basic file structured described in the sass [docs](http://thesassway.com/beginner/how-to-structure-a-sass-project) and our own custom structure.

```
- stylesheets
  - variables                   # 
  - mixins                      # 
  - partials
    - base                      # contains basic sheets, see sass guide above
    - components                # custom components, example large button
    - template                  # specific to a website template or app
    - site                      # specific to entire website or app, example navigation
    - overrides                 # used to override things we don't have control over
  - vendor                      # anything that comes from a vendor that we need in a project
  - bc-main.scss                # generic baltimore county styles
  - {siteNamespace}-main.scss   # site / app specific styles
```