## Filters
- [`ucfwp_gallery_display`](#ucfwp_gallery_display)
- [`ucfwp_gallery_valid_col_options`](#ucfwp_gallery_valid_col_options)
- [`ucfwp_gallery_default_col_options`](#ucfwp_gallery_default_col_options)

-----

## `ucfwp_gallery_display`

Called in `ucfwp_gallery_overrides()`.  Allows overriding of the markup generated for galleries in this theme.

### Parameters
- `$markup` _string_

    The generated gallery markup

- `$gallery_id` _string_

    Unique ID attribute for the gallery's outermost wrapper element.
- `$attachments` _array_

    Array of attachment post objects.
- `$atts` _array_

    The attributes from the gallery shortcode.

### Return

_string_: The gallery markup

-----

## `ucfwp_gallery_valid_col_options`

Called by `ucfwp_gallery_get_valid_col_options()`.  Returns all the valid size options for a gallery's columns.

### Parameters
- `$sizes` _array_

    Array of integers representing valid `.col-*` sizes

### Return

_array_: Array of integers representing valid `.col-*` sizes

-----

## `ucfwp_gallery_default_col_options`

Called by `ucfwp_gallery_get_default_col_options()`.  Returns a default set of gallery column sizes per Athena Framework breakpoint.

### Parameters
- `$size_defaults` _array_

    Associative array of per-breakpoint names and size integers.  Expected format:

    ```php
    array(
        'column_size'    => 12,
        'column_size_sm' => 6,
        'column_size_md' => 6,
        'column_size_lg' => 4,
        'column_size_xl' => 3
    )
    ```

### Return

_array_: Associative array of per-breakpoint names and size integers.
