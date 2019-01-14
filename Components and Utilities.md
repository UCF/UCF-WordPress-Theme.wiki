# This page is a work in progress--please check back soon.

-----

In addition to having access to [Athena Framework styles](https://ucf.github.io/Athena-Framework/), the components and utilities listed below are available for use with the UCF WordPress Theme:

## Navigation

### Components
- [Chevron lists](#chevron-lists)
- [Count up (animated number increments)](#animated-number-increments)
- [Fact grids, icons](#fact-grid-icons)
- [Media background video start/stop buttons](#media-background-video-startstop-buttons)

### Utilities
- [Box shadows](#box-shadows)
- [Rotate](#rotate)
- [Text shadows](#text-shadows)

-----

## Chevron lists

TODO

-----

## Count up (animated number increments)

![Demo of number animation](img/count-up.gif)

Animate numbers on page load using the `.count-up` class and optional data attributes.  The animation will only run once.

Supports numbers that include commas, but other characters are not supported (e.g. decimals, dollar signs) and are removed when the increment animation begins.

Use sparingly!  This feature is best suited for promotional/marketing percentages and statistics.

### Usage

#### Basic

```html
<span class="count-up">12,345</span>
```

#### With "$", "%", other characters
Need to increment a percentage, dollar amount, or decimal value?  Wrap valid numbers in separate `<span>`'s, like so:
```html
<span class="count-up">75</span>%

$<span class="count-up">12,345</span>.<span class="count-up">67</span>
```

### Options

| _Option_ | _Description_ | _Default_ |
| -------- | ------------- | --------- |
| `data-start` | The number the animation should start from | `0` |
| `data-num` | The number that the animation should complete with | The number wrapped within the `.count-up` element |

#### Usage with data-attribute options
```html
<span class="count-up" data-start="5" data-num="10">10</span>
```

-----

## Fact grids, icons

![Demo of basic fact grid](img/fact-grid-sm.jpg)

![Demo of fact grid using Athena grid classes](img/fact-grid-lg.jpg)

Fact grids provide a large, stylized option for displaying statistics and other pieces of information.  The fact grid classes are designed to be used on their own, or in conjunction with Athena rows and columns for more advanced layout generation.

By default, fact blocks will be 100% width stacked at the -xs breakpoint, then be 50% wide at -sm+ (creating rows of 2 blocks each).  If Athena grid classes are also used, the `.col-` sizes will take effect instead.

### Fact grid usage

#### Basic usage
Creates a 2x2 fact grid:

```html
<div class="fact-grid-wrap">
  <div class="fact-grid">
    <div class="fact-block">...</div>
    <div class="fact-block">...</div>
    <div class="fact-block">...</div>
    <div class="fact-block">...</div>
  </div>
</div>
```

#### With Athena rows + columns
Creates a 1x3 row of blocks.  (Example uses the Athena Shortcodes Plugin)

```html
[container class="fact-grid-wrap"]
[row class="fact-grid"]
[col sm="4" class="fact-block"]...[/col]
[col sm="4" class="fact-block"]...[/col]
[col sm="4" class="fact-block"]...[/col]
[/row]
[/container]
```

### Fact block usage

Fact grids are expected to contain an even number of fact blocks.

Fact blocks should consist of two parts: a header (either an icon, or arbitrary text), and some descriptive content.

#### With a text header
Text-based fact headers are expected to be used in conjunction with other utility classes to modify font face, size, etc.  **Remember to test your font overrides at all breakpoints to ensure your text fits at all supported screen sizes.**

```html
<div class="fact-block">
  <aside>
    <div class="fact-header">123,456</div>
    <p>My description</p>
  </aside>
</div>
```

#### With an image/icon header
If your image contains text not included in the fact description, remember to add it to the `<img>` alt text!
```html
<div class="fact-block">
  <aside>
    <img class="fact-header fact-header-icon img-fluid" src="..." alt="...">
    <p>My description</p>
  </aside>
</div>
```

#### Using image/icon and text headers together
Use the `.fact-header-lg` class in conjunction with `.fact-header` to enforce fixed heights and vertical positioning across all fact headers within a grid.
```html
<div class="fact-block">
  <aside>
    <div class="fact-header fact-header-lg">123,456</div>
    <p>My description</p>
  </aside>
</div>
<div class="fact-block">
  <aside>
    <img class="fact-header fact-header-lg fact-header-icon img-fluid" src="..." alt="...">
    <p>My description</p>
  </aside>
</div>
```

### Classes

#### `.fact-grid-wrap`
The outer wrapper element for a fact grid.  Required.  Can be combined with Athena `.container`'s.

#### `.fact-grid-row`
Contains single rows of fact blocks.  Required.  Can be combined with Athena `.row`'s.

#### `.fact-block`
Outermost element for a single fact block.  Required.  Can be combined with Athena's `.col-*` classes.

#### `.fact-header`
Represents a header within a fact block.  Required for all fact headers (image or text).

#### `.fact-header-lg`
Optional header modifier class that enforces a fixed height on the fact header for consistency across all blocks in the grid.

#### `.fact-header-icon`
Header modifier class for image-based fact headers only.  Enforces a fixed height for image/icon fact headers at the -xs breakpoint.

-----

## Media background video start/stop buttons

![Demo of media background video toggle button](img/media-background-video-toggler.gif)

This theme comes with built-in JavaScript and utility classes for defining buttons that pause/play media background videos.  Playback settings are stored per-user via a cookie.  If a user disables playback on one page, it is disabled on subsequent page loads.

This button is always applied to page headers that include video.  This button should _always_ be included on _any_ media background video for [accessibility reasons](https://ucf.github.io/Athena-Framework/utilities/media-backgrounds/#media-background-video-accessibility); do not attempt to hide, disable, or exclude it.

**Need to include a media background programatically in a child theme?**  Use existing media background utility functions to generate a media background; see [includes/media-backgrounds.php](https://github.com/UCF/UCF-WordPress-Theme/blob/master/includes/media-backgrounds.php).

### Usage

```html
<div class="media-background-container">
  <video class="hidden-xs-down media-background media-background-video object-fit-cover" muted>
    ...
  </video>
  <button class="media-background-video-toggle btn play-enabled hidden-xs-up" type="button" data-toggle="button" aria-pressed="false" aria-label="Play or pause background videos">
    <span class="fa fa-pause media-background-video-pause" aria-hidden="true"></span>
    <span class="fa fa-play media-background-video-play" aria-hidden="true"></span>
  </button>
</div>
```

-----

## Box shadows

TODO

-----

## Rotate

TODO

-----

## Text shadows

TODO
