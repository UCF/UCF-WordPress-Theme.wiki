## Navigation

### Action functions
- [`ucfwp_enqueue_frontend_assets`](#ucfwp_enqueue_frontend_assets)
- [`ucfwp_enqueue_jquery`](#ucfwp_enqueue_jquery)
- [`ucfwp_add_meta_tags`](#ucfwp_add_meta_tags)
- [`ucfwp_add_chartbeat`](`#ucfwp_add_chartbeat`)
- [`ucfwp_add_google_analytics`](`#ucfwp_add_google_analytics`)
- [`ucfwp_google_tag_manager_dl`](`#ucfwp_google_tag_manager_dl`)
- [`ucfwp_google_tag_manager`](`#ucfwp_google_tag_manager`)
- [`ucfwp_google_tag_manager_noscript`](`#ucfwp_google_tag_manager_noscript`)
- [`ucfwp_add_favicon_default`](#ucfwp_add_favicon_default)

### Filter functions
- [`ucfwp_add_id_to_ucfhb`](#ucfwp_add_id_to_ucfhb)

-----

## `ucfwp_enqueue_frontend_assets`
**Hooks into:** `wp_enqueue_scripts`

**Priority:** 10 (default)

Enqueues front-end CSS and JS, including a Cloud.Typography CSS key and localized scripts.

-----

## `ucfwp_enqueue_jquery`
**Hooks into:** `wp_enqueue_scripts`

**Priority:** 1

De-registers and re-registers a CDN-hosted version of jQuery early in either the document footer (default as of v0.7.3) or the document header, depending on the site's "jQuery Enqueue Location" Customizer setting value.

-----

## `ucfwp_add_meta_tags`
**Hooks into:** `wp_head`

**Priority:** 1

Prints meta tags, including a Google site verification meta tag, in the document head.

-----

## `ucfwp_add_chartbeat`
**Hooks into:** `wp_footer`

**Priority:** 10 (default)

Prints Chartbeat tracking code in the footer if a UID and Domain are set in the Customizer.

-----

## `ucfwp_add_google_analytics`
**Hooks into:** `wp_head`

**Priority:** 10 (default)

Adds Google Analytics script to the document head.

**NOTE**: If a Google Tag Manager ID is provided in the Customizer, this hook will have no effect.

-----

## `ucfwp_google_tag_manager_dl`
**Hooks into:** `wp_head`

**Priority:** 2

Prints the Google Tag Manager data layer snippet in the document head if a GTM ID is set in the Customizer.

-----

## `ucfwp_google_tag_manager`
**Hooks into:** `wp_head`

**Priority:** 3

Prints the Google Tag Manager script tag in the document head if a GTM ID is set in the Customizer.

-----

## `ucfwp_google_tag_manager_noscript`
**Hooks into:** `after_body_open` [[(more info)|Hooks—Header and Footer#after_body_open]]

**Priority:** 0

Prints the Google Tag Manager noscript snippet using the GTM ID set in the Customizer.

-----

## `ucfwp_add_favicon_default`
**Hooks into:** `wp_head`

**Priority:** 10 (default)

Sets a default favicon if a site icon is not already set.

-----

## `ucfwp_add_id_to_ucfhb`
**Hooks into:** `clean_url`

**Priority:** 10

Adds a necessary ID attribute to the generated university header script in the document head.  See [universityheader.ucf.edu](https://universityheader.ucf.edu) for more information.
