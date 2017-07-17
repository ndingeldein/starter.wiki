[Basic collection](Basic-Collections) that contains banner images for the website.

View the [Banner Images](Basic-Collections#banner-images) section on the [Basic Collections](Basic-Collections) page for directions on creating the Banner Images collection.

# On This Page
- [Implemenation](#implemenation)

# Implemenation
The default banner that appears at the top of each page can have a background image.

The website code will search the [Banner Images](Banner-Images) collection for an image with a name that corresponds with the [page url slug](Pages#page-urls) of the current page. The following will happen depending on if a matching image is found.

- If an image is found then that image will be applied as the [Banner](Banner) background image.
- If no image with a name that matches is found then the code will look for an image with the name 'default'. If one is found then that image will be applied as the [Banner](Banner) background image.
- If there is no `default` image uploaded in the Banner Images collection then no background image will be applied.
