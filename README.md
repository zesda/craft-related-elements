# Related Elements

Displays related elements of an entry, category or asset in the control panel edit view sidebar.

<img src="screenshot.png" alt="Screenshot" width="500">

## Features

- **References** and **Referenced by** sections, paginated independently.
- **Show more / show less** — `initialLimit` elements load first; further pages load on demand without a page reload.
- **Native element chips** — elements use Craft's own chips, including status, thumbnails, action menus and the editor slideout.
- **Element type labels** — optional pill labels (Entry, Category, Asset, Tag) shown next to each element, toggled via `showElementTypeLabel`.

## Extra features

Additions in this fork that are not in [MindseekerMedia/craft-related-elements](https://github.com/MindseekerMedia/craft-related-elements).

- **Group headings with counts** — direct relations are grouped under their Craft section, category group, asset volume or tag group, with the total number of elements in each group. Elements inside nested fields are listed under the field name instead, and are not included in the counts.
- **Field handle tooltips** — each References group heading has an info icon listing the handles of the fields on the current element that create those relations. Handles use Craft's handle chip and can be copied with a click.
- **Batched loading** — each page of related elements loads with one query per element type instead of one per element, and group totals are calculated in the page query rather than a second one. Large relation sets are evaluated once per request.

## Requirements

This plugin requires Craft CMS 5.0.0 or later, and PHP 8.2 or later.

## Installation

You can install this plugin from the Plugin Store or with Composer.

### From the Plugin Store

Go to the Plugin Store in your project's Control Panel and search for "Related Elements". Then press "Install".

### With Composer

Open your terminal and run the following commands:

```bash
# go to the project directory
cd /path/to/my-project.test

# tell Composer to load the plugin
composer require mindseeker-media/craft-related-elements

# tell Craft to install the plugin
./craft plugin/install related-elements
```

## Configuration

Configure options in the control panel under Settings → Related Elements or create a configuration file config/related-elements.php.

```php
<?php

return [
    'enableNestedElements' => true,
    'initialLimit' => 10,
    'showElementTypeLabel' => true,
    'defaultElementTypes' => ['entries', 'categories', 'assets', 'tags'],
    'enabledEntryTypeUids' => [],
    'enabledSectionUids' => [],
];
```

### Settings

- **enableNestedElements** (boolean, default: `true`) - Whether to display the related elements that exist inside Content Block, CKEditor, Matrix or Neo fields of an element. Content Block support requires Craft 5.8 or later.
- **initialLimit** (integer, default: `10`) - Number of related elements to show initially before requiring "Show More" to expand the list.
- **showElementTypeLabel** (boolean, default: `true`) - Whether to display the element type labels (Entry, Category, Asset, Tag) next to each related element.
- **defaultElementTypes** (array, default: all types) - Element types shown in the sidebar. Supported values are `entries`, `categories`, `assets`, and `tags`.
- **enabledEntryTypeUids** (array, default: `[]`) - Entry type UIDs where the sidebar is enabled. An empty array or `['*']` enables all entry types.
- **enabledSectionUids** (array, default: `[]`) - Section UIDs where the sidebar is enabled. An empty array or `['*']` enables all sections.

The initial limit is applied separately to the **References** and **Referenced by** sections. Each section loads additional results on demand, so large relationship sets are not loaded into memory when the editor opens.

With nested elements enabled, **References** includes CKEditor and Matrix entries themselves, plus supported related elements inside Content Block, CKEditor, Matrix, and Neo fields at any nesting depth. Content Blocks and Neo blocks act as containers; their related elements are listed under the field name. **Referenced by** resolves nested sources to their top-level owners, including shared owners. Relationships use Craft's relation and ownership tables, without scanning every entry. Incoming results exclude drafts, revisions, and deleted containers.
