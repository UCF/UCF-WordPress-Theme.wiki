As of v0.4.0, The UCF WordPress Theme is configured to use template parts for displaying distinct chunks within templates.  Template parts in the UCF WordPress Theme can be overridden within a child theme by simply redefining the template in the child theme at the same location (`template-parts/filename.php`).

Barring some exceptions for backward compatibility with older versions of the theme, all template parts are loaded using WordPress's built-in function [`get_template_part()`](https://developer.wordpress.org/reference/functions/get_template_part/) under the hood.

Filenames for these template parts consist of two chunks: a **slug**, which corresponds to one of the four template part types listed above, and an optional **name**.  The slug and name are separated by a single dash "-" (`{slug}-{name}.php`).  Template parts without a name are considered the default template part for that given slug.

----

## What are template parts for?

**Overriding a template part and/or defining your own in a child theme are the ideal ways to modify how your site displays header, navigation and footer content.**  Aim to add/edit template part(s) before attempting to add a custom header.php or footer.php to your child theme.

-----

## What template parts are available in this theme?

This theme is configured to utilize four types of template parts: `header`, `header_content`, `nav`, and `footer`.  Available template parts for each type are as follows:

### `header` template parts
Markup that surrounds header content.  Having template parts for these, separate from their inner contents, helps reduce the number of template parts to maintain--particularly for combinations of headers that utilize background images/videos.

- Default / `""`
- Media / `"media"`

### `header_content` template parts
Template parts that display a post/page's title, subtitle, etc.

- Default / `""`
- Title and Subtitle / `"title_subtitle"`
- Custom / `"custom"`

### `nav` template parts
Markup for your site's top-level navigation.  These template parts should display a `<nav>` element.

- Default / `""`
- Main Site (ucf.edu) / `"mainsite"`

### `footer` template parts
Markup for your site's top-level footer.  Should display a `<footer>` element if footer content (e.g. widgets) is available for display.

- Default / `""`

-----

## When and how do template parts get used?

What template part gets loaded usually depends on the type of content being requested and its metadata.  For headers, the type that gets utilized depends on whether or not a header image is uploaded for the given object.  Header content types are then determined by the object's header type and whether that object's "Header Content - Type of Content" field is set to "Title and subtitle" or "Custom content".

See the diagram below for a visual breakdown of all header + header content combinations available out of the box:

[![Diagram of template part behavior in the UCF WordPress Theme](img/template-part-behavior.jpg)](img/template-part-behavior.jpg)

See below for a more comprehensive listing of conditions in which a particular template part gets used:

<table>
    <thead>
        <tr>
            <th>Template part type (slug)</th>
            <th>Template part name</th>
            <th>Filename</th>
            <th>When it's used</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>header</code></td>
            <td>Default / <code>""</code></td>
            <td><code>template-parts/header.php</code></td>
            <td>When a header image/video <em>is not</em> set on the post/page</td>
        </tr>
        <tr>
            <td><code>header</code></td>
            <td>Media / <code>"media"</code></td>
            <td><code>template-parts/header-media.php</code></td>
            <td>When a header image/video <em>is</em> set on the post/page</td>
        </tr>
        <tr>
            <td><code>header_content</code></td>
            <td>Default / <code>""</code></td>
            <td><code>template-parts/header_content.php</code></td>
            <td>When a header image/video <em>is not</em> set (<code>header</code> is <code>""</code>), and the header content type is set to "Title and Subtitle" on the post/page</td>
        </tr>
        <tr>
            <td><code>header_content</code></td>
            <td>Title and Subtitle / <code>"title_subtitle"</code></td>
            <td><code>template-parts/header_content-title_subtitle.php</code></td>
            <td>When a header image/video <em>is</em> set (<code>header</code> is <code>"media"</code>), and the header content type is set to "Title and Subtitle" on the post/page</td>
        </tr>
        <tr>
            <td><code>header_content</code></td>
            <td>Custom / <code>"custom"</code></td>
            <td><code>template-parts/header_content-custom.php</code></td>
            <td>When the header content type is set to "Custom" on the post/page</td>
        </tr>
        <tr>
            <td><code>nav</code></td>
            <td>Default / <code>""</code></td>
            <td><code>template-parts/nav.php</code></td>
            <td>When a menu has been assigned to the <code>header-menu</code> menu location</td>
        </tr>
        <tr>
            <td><code>nav</code></td>
            <td>Main Site (ucf.edu) / <code>"mainsite"</code></td>
            <td><code>template-parts/nav-mainsite.php</code></td>
            <td>When no menu has been assigned to the <code>header-menu</code> menu location</td>
        </tr>
        <tr>
            <td><code>footer</code></td>
            <td>Default / <code>""</code></td>
            <td><code>template-parts/footer.php</code></td>
            <td>Always loaded by default</td>
        </tr>
    </tbody>
</table>

-----

## How do I override an existing template part?

If you just want to modify the markup generated in an existing template part, and don't wish to modify how/when it's loaded, simply copy that file from the UCF WordPress Theme into your child theme, make your desired modifications, and save it in a `template-parts/` subdirectory using the same filename.  Like other theme templates, the template part defined in your child theme will be prioritized over the equivalent template part in the UCF WordPress Theme.

-----

## How do I load a new template part from my child theme?

Creating a new template part consists of two steps:
1) Create the new template part file in your child theme, and
2) Add logic that determines when that template part should be used.

To create the new template part file, simply create a new PHP file, following the [template part naming schema outlined above](#what-template-parts-are-available-in-this-theme), and save it in your child theme in a folder called `template-parts/`.  The name of this directory is important--it's where WordPress is configured to look when retrieving template part files.

Once your new template part is created, you'll need to add logic that tells the UCF WordPress Theme when to use it.  While the UCF WordPress Theme includes its own logic for determing what template parts to load, [[each type of template part has its own filter hook|Hooks—Template Parts]] that allows the logic behind picking a template part to be overridden within a child theme.

Say, for instance, your site uses a custom post type `stuff` that needs its own unique type of header.  In a child theme, you'd create a new template part, `template-parts/header-stuff.php`, and add the following to your child theme's `functions.php`:

```php
function mytheme_get_header_type( $header_type, $object ) {
    if ( $object instanceof WP_Post && $object->post_type === 'stuff' ) {
        $header_type = 'stuff';
    }
    return $header_type;
}

add_filter( 'ucfwp_get_header_type', 'mytheme_get_header_type', 10, 2 );
```

Now, whenever you load a "stuff" post, your custom header template part will be loaded.
