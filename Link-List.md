## Overview

The link list provides a list of easily selectable links to the user

## Usage Guidelines

TODO: dan will put something really smart here

## Usability Guidelines

TODO: dan will put something really smart here

## Child Components
- Icon (link would go here)
- Link (link would go here)

## Data Requirements
| Name | Type   | Description                |
|---|---|---|
| Icon | string | Font Awesome specific icon |
| Destination Url | string | Destination url that will be used |
| Link Text | string | link text to display to the user |

## Examples

### Default

TODO: Render the component here

**Markup**
```html
<div class="bc_link-list">
  <a class="bc_link-list_item bc_link" href="/popular-service-1">
    <i class="fas fas-clock bc_icon"></i> Popular Service 1
  </a>
  <a class="bc_link-list_item bc_link" href="/popular-service-2">
    <i class="fas fas-clock bc_icon"></i> Popular Service 2
  </a>
  <a class="bc_link-list_item bc_link" href="/popular-service-3">
    <i class="fas fas-clock bc_icon"></i> Popular Service 3
  </a>
</div>
```