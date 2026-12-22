---
layout:   post
title:    Post with hero image
subtitle: Adding subtitles couldn't be easier
date:     2017-04-14 13:20:50 +0100
last_modified_at: 2017-05-07 22:02:07 +0100
author: author
header:
    layout: hero
    vh: vh-50 vh-75-m vh-100-l
    navigation: fancy
    image: /img/DANANG_Nam-An-Resort_Boat_Garden_YC_016.jpg
    caption: "[alternatyves](https://alternatyves.com/)"

categories:
    - post formatting
tags:
    - header
---

To add a hero image to any blog post header, simply add the following in that posts YAML front-matter.

```yaml
header:
    layout: hero # Choose hero or header
    vh: vh-50 vh-75-m vh-100-l  # Set a custom vertical height for mobile/tablet/desktop.
    navigation: fancy # Choose your navigation. Leave blank for white background nav.
    image: /assets/images/stars-large.jpg # Set a background image.
    caption: "Photo credit: [Unsplash](https://unsplash.com)" # Create captions with support for markdown urls.
```

***

---
layout:   post
title:    Post with hero image
subtitle: Adding subtitles couldn't be easier
date:     2017-04-13 13:20:50 +0100
last_modified_at: 2017-05-06 21:05:37 +0100
author: alternatyves
header:
    layout: hero
    class: bg-light-red

categories:
    - post formatting
tags:
    - header
---

To add a hero image to any blog post header, simply add the following in that posts YAML front-matter.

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

image: /img/DANANG_Nam-An-Resort_Boat_Garden_YC_016.jpg
caption: "[alternatyves](https://alternatyves.com/)"
