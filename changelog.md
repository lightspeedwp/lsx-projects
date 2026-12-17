# Change log

## [Unreleased]

### Changed

- Bumped phpunit/phpunit to 13.5.4 (dev tooling)

### Security

- Bumped wp-coding-standards/wpcs to patch GHSA-3pwp-g2mj-5p3v
- Bumped composer/installers to 2.4.0 to patch GHSA-cq4x-wmwc-7frq (path traversal)

## [[2.0.0]] - In development

### Removed
- Removed the post relation custom fields (services, team, testimonials and woocommerce)
- Removed the project detail fields (client, client logo, finished url, alt products)

## [[1.2.0]] - 2023-01-16 (not released)

### Added

- Adding support for blocks on the single portfolio pages.
- Added related products options to projects sidebar on single page.
- Added compatibility for LSX Search for archive pages.
- Added project type taxonomy.

### Changed

- Changed UIX library for CMB2.
- Changed the archive template to display 2 projects instead of 3.

### Fixed
- Fixed color links for the archive page.

### Security

- Updating dependencies to prevent vulnerabilities.
- Updating PHPCS options for better code.
- General testing to ensure compatibility with latest WordPress version (5.5.1).
- General testing to ensure compatibility with latest LSX Theme version (2.9).

## [[1.1.3]](https://github.com/lightspeeddevelopment/lsx-projects/releases/tag/1.1.3) - 2020-03-30

### Fixed

- Fixed issue `PHP Deprecated: dbx_post_advanced is deprecated since version 3.7.0! Use add_meta_boxes instead`.

### Security

- Updating dependencies to prevent vulnerabilities.
- General testing to ensure compatibility with latest WordPress version (5.4).
- General testing to ensure compatibility with latest LSX Theme version (2.7).

## [[1.1.2]]()

### Added

- Stopped the Project Contact form from displaying on all pages.
- Adding the .gitattributes file to remove unnecessary files from the WordPress version.

## [[1.1.1]]()

### Added

- Added compatibility with LSX Videos.
- Added compatibility with LSX Search.
- Fixed PHP warning issues.
- Fixed "lazy load images" on loading size (width).
- Fixed list item when there is not image.

## [[1.1.0]](https://github.com/lightspeeddevelopment/lsx-projects/releases/tag/v1.1.0) - 2017-10-10

### Added

Added compatibility with LSX 2.0.

- New project structure.
- UIX copied from TO 1.1 + Fixed issue with sub tabs click (settings).

### Fixed

- Fixed scripts/styles loading order.
- Fixed small issues.

## [[1.0.5]]()

### Added

- Plugin Settings added: Disable Single and Placeholder Image.
- Excerpt length setting added.
- Dashicon icon added for CPT.
- TinyMCE shortcode button icon updated.
- Template tag added.
- Readme Updated.
- Now compatible with Homepage Control.

## [[1.0.4]]()

### Added

- Shortcode button and UI in editor.
- Metakey updates.
- Shortcode output restructured.
- Responsive and center image settings removed.

## [[1.0.5]]()

### Added

- Added more custom fields.

## [[1.0.2]]()

### Added

- Switched to Human Made version of Custom-Meta-Boxes class - https://github.com/humanmade/Custom-Meta-Boxes.

## [[1.0.1]]()

### Added

- Added order and orderby parameters for shortcode and widget.
- General code cleanup.
- Bug fix: LinkedIn field now calling the correct meta key, was previously duplicating the Facebook link.
- 1 column layout now supported.

## [[1.0.0]]()

### Added

- Initial Release.
