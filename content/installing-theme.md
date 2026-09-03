---
title: "Installing Theme"
description: "Before using this theme, you have to install WordPress. To install WordPress, just follow the instructions in the WordPress documentation."
---

Before using this theme, you have to install WordPress. To install WordPress, just follow the instructions in the [WordPress documentation](https://developer.wordpress.org/advanced-administration/before-install/howto-install/).

There are two ways to install the Blank theme:

- **First way (backend upload):** In the Dashboard, go to **Appearance » Themes**. Click **Install Themes » Upload** and upload the `blank.zip` file. Once uploaded, activate the theme.
- **Second way (FTP):** Extract the `blank.zip` file and upload the *blank* folder to `/wp-content/themes/` on your server, then activate it.

**Important:** the package you downloaded from ThemeForest is not the theme itself. Unzip that package until you get a file called `blank.zip` — that is the actual theme file. If you get the error “Stylesheet is missing”, you uploaded the wrong zip.

![Appearance > Themes screen with the Install Themes and Upload options](/blank/assets/blank-install-themes.jpg)

![Uploading the blank.zip theme file](/blank/assets/blank-upload.jpg)

![Activating the Blank theme after upload](/blank/assets/blank-activate.jpg)

**Important note:** if your site has no content (no posts, no pages), there is nothing else to do. But if your site already has posts, use a plugin such as [Regenerate Thumbnails](https://wordpress.org/plugins/regenerate-thumbnails/) or [Ajax Thumbnail Rebuild](https://wordpress.org/plugins/ajax-thumbnail-rebuild/) to generate the thumbnail sizes Blank needs. Install and run it after activating Blank.
