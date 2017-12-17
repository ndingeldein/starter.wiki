[Basic collection](Basic-Collections) that contains banner images for the website.

There is an example of the default implementation for this [basic collection](Basic-Collections) at <http://starter.modiphy.com/default>. You can view the flux collection the example is using [here](http://flux.modiphy.com/site/manage/196#1741).

# On This Page
- [Implemenation](#implemenation)

# Implemenation
The default banner that appears at the top of each page can have a background image.

The website code will search the [Banner Images](Banner-Images) collection for an image with a name that corresponds with the [page url slug](Pages#page-urls) of the current page. The following will happen depending on if a matching image is found.

## Banner Image Found
If an image is found then that image will be applied as the [Banner](Banner) background image.

## Banner Image Not Found
If no image with a name that matches is found then the code will look for an image with the name `default`. If one is found then that image will be applied as the [Banner](Banner) background image.

If there is no `default` image uploaded in the Banner Images collection then no background image will be applied.
