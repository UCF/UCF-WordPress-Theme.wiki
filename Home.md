Welcome to the UCF WordPress Theme wiki! This documentation is intended for anyone adding content to a site with this theme activated, and for developers that maintain sites using it.

**This documentation assumes a basic understanding of WordPress and how to create and manage content.**  If you're new to WordPress, please take the time to [familiarize yourself with the basics](https://wordpress.org/support/article/wordpress-lessons/) until you're comfortable with using the admin interface.

## Navigation
- [About this theme](#about-this-theme)
- [Technical requirements](#technical-requirements)

-----

## About this theme

[[https://github.com/UCF/UCF-WordPress-Theme/raw/master/screenshot.png]]

The UCF WordPress Theme is a WordPress theme developed by UCF Web Communications, intended for use as a baseline branded theme or the foundation for a child theme.

This theme is built using the [Athena Framework](https://ucf.github.io/Athena-Framework/), a front-end web framework that provides mobile-first responsive styles tailored to UCF's brand guidelines.  We strongly recommend that both content editors and developers familiarize themselves with the Athena Framework to better understand this theme and how to style content using it.

### Project goals
This theme was built to provide a consistent look+feel and user experience for UCF websites, and to provide a common foundation of templates and logic for child themes.  It's designed to be used as-is, but is also heavily extensible and overridable for those that need something more custom.  Many functions within the theme are [pluggable](https://developer.wordpress.org/themes/advanced-topics/child-themes/#using-functions-php), or include custom [actions and filters](https://codex.wordpress.org/Plugin_API#Hooks:_Actions_and_Filters) usable by child themes or plugins to modify how some functions behave.

### Should I use this theme on my site?
This theme is not built for any specific website--it is suitable for use on front-facing department, organization, or other generic university websites, and is capable of being used on a wide range of projects.  That being said, do keep in mind [UCF's brand guidelines for web](https://www.ucf.edu/brand/applying-our-brand/online/") and ask yourself if this theme, or WordPress in general, is an appropriate solution for your needs.

If your site requires custom templates or style modifications that aren't already provided in the UCF WordPress Theme, you should develop a dependent [child theme](https://developer.wordpress.org/themes/advanced-topics/child-themes/) that includes the additional templates, logic, and/or styles that you require.

-----

## Technical requirements

### Installation requirements
Please see the [[Installation docs|Installation#installation-requirements]] for detailed installation requirements.

### Browser compatibility
This theme is compatible with the following browsers:
* Chrome: Latest 2 versions (desktop and mobile)
* Firefox: Latest 2 versions (desktop and mobile)
* Safari: Latest 2 versions (desktop and mobile)
* Edge: Latest 2 versions
* Internet Explorer: IE 11

Browsers not listed here are not explicitly supported and may not display sites using this theme correctly.
