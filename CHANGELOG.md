# Release Notes for Related Elements

## 1.5.1 - 2026-11-28

### Changed

- Load each page of related elements with one query per element type instead of one query per element.
- Calculate group heading totals in the page query instead of a second query, so large relation sets are evaluated once per request.
- Cache nested field labels while building a page.

## 1.5.0 - 2026-11-27

### Added

- Group headings with the total element count for each section, category group, asset volume or tag group.
- Field handle tooltips on References group headings, listing the fields on the current element that create those relations.

### Changed

- Rebased on upstream 1.3.2. This replaces the fork's 1.2.x–1.4.x sidebar implementation with upstream's service, controller and native-chip templates.

### Removed

- `allowedSections`; use `enabledSectionUids`.
- `enableTemplateCache`; the sidebar is no longer rendered from a single cached HTML blob.
- `outgoingLimit` and `incomingLimit`; use `initialLimit` with "Show more" pagination.

## 1.3.2 - 2026-11-22

### Fixed

- Fix the sidebar box overflowing the asset details pane when related element titles are long; titles now truncate with an ellipsis (#29).

## 1.3.1 - 2026-10-18

### Fixed

- Fix incoming relationship queries failing on PostgreSQL due to an unquoted recursive CTE name (#28).

## 1.3.0 - 2026-10-07

### Added

- Independent server-side pagination for the References and Referenced by sections.
- Global relation-type filters.
- Entry-type scoping via plugin settings or `enabledEntryTypeUids` configuration.
- Section scoping via plugin settings or `enabledSectionUids` configuration.

### Fixed

- Prevent memory exhaustion when elements have thousands of relationships.
- Include nested CKEditor and Matrix entries even when they contain no relational fields.
- Resolve incoming CKEditor, Matrix, and Neo relationships through all nesting levels and shared owners.
- Keep nested field labels on the ownership path of the element being edited.
- Resolve nested Content Block relationships in both directions and include their field labels.
- Exclude deleted containers and historical draft/revision sources from incoming relationships.
- Keep pagination available when the first result page contains only inaccessible elements.
- Initialize native chip action menus and scripts for paginated results.
- Exclude canonical self-references when editing drafts.
- Avoid retaining detached sidebar selections in window event listeners.
- Return empty relationship lists for unsaved elements.
- Match custom entry-type icon colors to Craft's control panel palette.

## 1.2.0 - 2025-05-29

### Added

- "Show More" functionality to limit visible related elements with configurable initial limit.
- New `initialLimit` setting to control how many elements are shown initially (default: 10).
- New `showElementTypeLabel` setting to control whether element type labels (Entry, Category, Asset, Tag) are displayed next to each related element (default: true).
- Support for CKEditor field related entries.
- Custom icon and color support for entry types.

### Changed

- Related elements are now organized based on relationship direction.

## 1.1.4 - 2025-04-28

### Fixed

- Error handling for related elements without fieldLayout.

## 1.1.3 - 2025-04-09

### Added

- Improve error handling.

### Fixed

- Adjust element sidebar padding.
- Typo in settings instructions.

## 1.1.2 - 2025-01-13

### Fixed

- Prefer related elements from the current site.

## 1.1.1 - 2025-01-05

### Fixed

- Merge nested Neo & Matrix elements if multiple blocks are present.
- Recursively relate nested fields.
- Show related entries that don't exist in the primary site.

## 1.1.0 - 2024-10-06

### Added

- Support for nested elements in Matrix and Neo fields.

## 1.0.0 - 2024-09-17

### Added

- Initial release.
