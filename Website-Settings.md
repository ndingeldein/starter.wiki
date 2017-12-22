> **Note->** _This page refers to the Settings collection. For editing the website view please visit the [Change Website](Change-Website) page._

Generic items collection that is used for configuration and other miscellaneous settings.

There is an example of the default implementation for this [basic collection](Basic-Collections) at <http://starter.modiphy.com/default>. You can view the flux collection the example is using [here](http://flux.modiphy.com/site/manage/196#1730).

# Default Fields
Below are the current default fields for the Website Settings collection with an explanation of each

# Quick Links
- [Starter Site](#starter-site)
- [Show Scroll Logo](#show-scroll-logo)
- [Page Nav Type](#page-nav-type)
- [Hide Subnav](#hide-subnav)
- [Google Map Styles](#google-map-styles)
- [Google Map Zoom](#google-map-zoom)
- [Facebook Feed ID](#facebook-feed-id)

# Starter Site
If Checked will specify the site should be a [Starter Site](Starter-Site).  Currently the only differences for a [Starter Site](Starter-Site) is that the Navigation is hidden from the user and the Phone Number in the header remains visible on mobile devices.

![Check Starter Site](http://flux.modiphy.com/api/196?img=starter-site)

# Show Scroll Logo
## This field has been deprecated and no longer in use.
The logo is no longer replaced by the [Call to Action](Call-To-Action) on scroll. Please use this for reference for websites created before **12/1/2017**.

## Deprecated reference for Show Scroll Logo
If Checked will specify that the Mobile Logo from the [Assets](Assets) collection will show on desktop when scrolling instead of the Call To Action button which is the default behavior.

![Check Starter Site](http://flux.modiphy.com/api/196?img=check-show-scroll-logo)

### Unchecked
![Check Starter Site](http://flux.modiphy.com/api/196?img=show-Call-To-Action)
### Checked
![Check Starter Site](http://flux.modiphy.com/api/196?img=show-scroll-logo)

**Note->** _The Call To Action button will still show when scrolling on mobile devices even if `Show Scroll Logo` is checked._

# Hide Subnav
If checked will hide the subnav on the main navigation even if there are navitems with items nested underneath them.

![Check Starter Site](http://flux.modiphy.com/api/196?img=hide-subnav-checkbox)

## Unchecked
![Check Starter Site](http://flux.modiphy.com/api/196?img=show-subnav)
## Checked
Notice that services is rolled over and the subnav does not show.

![Check Starter Site](http://flux.modiphy.com/api/196?img=hide-subnav)

# Page Nav Type
Specifies the layout of the page nav.  The page nav appears on pages that have sub pages. For example with the following sitemap...

- About
- Services
    - Gliding
    - Flying
    - Falling
- Contact 

When the user is on the Services page the subnav items (Gliding, Flying, Falling) will be listed out underneath the html content.  You can see visual examples below for each Page Nav Type.

## Selecting Page Nav Type
Select from the desired layout from the Page Nav Type dropdown.

### Page Nav Types
- list
- grid-2-column
- grid-3-column
- grid-4-column

#### Page Nav Type Example
**Website Example**: http://starter.modiphy.com/galleries
**Flux Website Settings Example**: http://flux.modiphy.com/site/item/196/1730#20482

### list
Simply lists the items one on top of the other. [Banner Body](Pages#banner-body) field value will be displayed below the page name. If the [Banner Body](Pages#banner-body) field is empty then the [Meta Description](Pages#meta-description) field will be displayed.

### grid-2-column
Displays items in a 2 column grid.

**Note->**: _By default, columns are only activated from **tablet** onwards. This means columns are stacked on top of each other on mobile._

![Page Nav Type Dropdown](http://flux.modiphy.com/api/196?img=page-nav-2-column)

### grid-3-column
Displays items in a 3 column grid. On vertically oriented tablet devices (768w - 1023w) the items are currently displayed in a 2 column grid.

**Note->**: _By default, columns are only activated from **tablet** onwards. This means columns are stacked on top of each other on mobile._

![Page Nav Type Dropdown](http://flux.modiphy.com/api/196?img=page-nav-3-column)

### grid-4-column
Displays items in a 4 column grid. On vertically oriented tablet devices (768w - 1023w) the items are currently displayed in a 2 column grid. 

**Note->**: _By default, columns are only activated from **tablet** onwards. This means columns are stacked on top of each other on mobile._

In the image below even though there are only 3 items notice the extra space available for the 4th item.

![Page Nav Type Dropdown](http://flux.modiphy.com/api/196?img=page-nav-4-column)

# Google Map Styles
Paste Google Map Styles javascript here that will be applied to all Google Maps throughout the website.

## Resources

### Snazzymaps
[Snazzymaps](https://snazzymaps.com/) is a tool used to create and Google Map Styles and will output the Javascript that you can use to paste into the `Google Map Styles` field.

### Minify Javascript
Use [JSCompress](https://jscompress.com/) to minify the javascript if the styles are not already compressed.

### Google Maps Style Reference
If you are feeling inspired check out the official [Style Reference](https://developers.google.com/maps/documentation/javascript/style-reference) for Google Maps.

# Google Map Zoom
Controls the default zoom level of google maps throughout the website.  Can be an integer between 0 and 20.

## Details
From the official [Google Map Reference](https://developers.google.com/maps/documentation/javascript/tutorial#zoom-levels)
> The initial resolution at which to display the map is set by the zoom property, where zoom 0 corresponds to a map of the Earth fully zoomed out, and larger zoom levels zoom in at a higher resolution. Specify zoom level as an integer.

> The following list shows the approximate level of detail you can expect to see at each zoom level:

1: World
5: Landmass/continent
10: City
15: Streets
20: Buildings

# Facebook Feed ID
Used to define what Facebook Page Timeline to use on Facebook Feeds throughout the website.

## Finding Page ID
There are couple of different ways to do this. You can use this [link](https://hellboundbloggers.com/articles/find-facebook-profile-and-page-id/8516/) that gives a couple different ways to find either the Profile ID if is a personal page or the Page ID if it is a business page.
