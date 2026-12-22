---
layout:   post
title:    Another hero post
subtitle: This is a subtitle
date:     2017-04-13 13:20:50 +0100
last_modified_at: 2017-05-06 21:05:37 +0100
author: author
header:
    layout: hero
    class: bg-light-red
categories:
    - post formatting
tags:
    - header
---

To add a hero post with a color header, 

```yaml
header:
    layout: hero
    class: bg-light-red
```

This is another sample post matter:

```yaml
header:
    layout: hero        # Choose `hero` or `header`.
    navigation: fancy   # Optional: Set navigation to `fancy` to remove white navigation bar.
    class: bg-green     # Set a background colour class if not using a background image.
```

***

You can add a little bit of syling in the posts front-matter as well.

```yaml
header:
    layout: hero # Choose hero or header
    vh: vh-50 vh-75-m vh-100-l  # Set a custom vertical height for mobile/tablet/desktop.
    navigation: fancy # Choose your navigation. Leave blank for white background nav.
    image: /img/DANANG_Nam-An-Resort_Boat_Garden_YC_016.jpg # Set a background image.
    caption: "[alternatyves](https://alternatyves.com/)" # Create captions with support for markdown urls.
```
