---
title: "Post Options & Post Formats"
description: "Each post has a custom option panel named Post Options. If it’s not showing, check the Screen Options tab at the top right. Post options are designed mainly ..."
---

Each post has a custom option panel named **Post Options**. If it’s not showing, check the **Screen Options** tab at the top right. Post options are designed mainly for post formats — in each post, you only need to care about the options for the post format you intend to use.

### 1. Layout

![Post layout option](/blank/assets/blank-layout-option.jpg)

**Layout:** there are two layouts — fullwidth or medium (halfwidth) — for displaying the blog. If you ignore this option, the layout is taken from the Theme Options.

![Fullwidth and medium layout comparison](/blank/assets/blank-layouts.jpg)

**Display content or excerpt?** Choose whether the blog shows the full content or just an excerpt.

![Blog displaying full content](/blank/assets/blank-display-content.jpg)

![Blog displaying excerpt](/blank/assets/blank-display-excerpt.jpg)

**Blog thumbnail crop:** select *Yes* to display the featured image of this post at a fixed width/height on the blog, or *No* otherwise.

![Featured image without crop](/blank/assets/blank-nocrop.jpg)

![Featured image with crop](/blank/assets/blank-crop.jpg)

### 2. Featured image crop?

If you choose **crop**, the featured image is fixed in height (770×420px). If you choose **nocrop**, the featured image has auto height (770px wide, height depending on each image’s proportions).

### 3. Audio / Video options

There are only two options: **Media Code** and **Self-hosted Media URL**.

**Media Code** is common to both the Video and Audio formats. Paste a YouTube / Vimeo / DailyMotion / Hulu / SoundCloud URL here. Note: do not paste the embed code or the video ID — just the URL.

- **Wrong:** `<iframe width="560" height="315" src="https://www.youtube.com/embed/CXypB4tOlOc" frameborder="0" allowfullscreen></iframe>`
- **Wrong:** `CXypB4tOlOc`
- **Right:** `https://www.youtube.com/watch?v=CXypB4tOlOc`

For **Self-hosted Media URL**, paste your video/audio file URL here, for example:

- `http://yourdomain.com/path/path/filename.flv`
- `http://yourdomain.com/path/path/filename.mp3`

**Note:** if your post format is **video** and you’re using a **self-hosted video**, the featured image becomes the video placeholder image. You can remove the featured image if you don’t want this.

### 4. Link format options

This is very straightforward. The link text will be the post title.

### 5. Quote format options

The quote author name is obvious. The quote format has two versions: light and dark. For the light version, do *not* check **Colored Background** in the post options.

![Quote post format example](/blank/assets/blank-quote.jpg)

### 6. Gallery format options

If you publish a post in the gallery format, it takes all images attached to the post to build the gallery (the featured image is always first). In the gallery options you can decide which elements to show/hide, which animation effect to use (slide or fade), and whether to auto-play the slider.

The only tricky option is *Smooth height*. For example, if you have two images sized 600×500 and 600×400: with smooth height checked, the slider height is 500 when the first image is visible and 400 when the second is. Otherwise the slider height is fixed at 500px (the maximum height of all images in the slider).

![Gallery post format options](/blank/assets/blank-gallery.jpg)
