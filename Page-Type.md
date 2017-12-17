Listed below are the default page types that are available with sites that are created with the Starter Files. 

With each page type section you will find the following...
- A brief description
- Directions for setting up a [Page](Pages) of that [Type](Pages#type)
- An example with the following links.
  + Link to live example on <http://starter.modiphy.com>
  + Link to the corresponding page in the [flux starter files website](http://flux.modiphy.com/admin/sites?view=196)
  + If the page type uses the [content](Sections#content) field, a link to that page's content collection.

> **Note->** _Most of page types besides **default** require the [Content field](Pages#content) field to specify which collection contains the extra page content._

> **Note->** _Custom page types can be added to sites on an individual basis._

# Page Types
- [Default](#default)
- [Section](#section)
- [Google Map](#google-map)
- [Photo Gallery](#photo-gallery)
- [Facebook gallery](#facebook-gallery)
- [Facebook Album](#facebook-album)
- [Facebook Feed](#facebook-feed)
- [Accordion](#accordion)
- [Blog](#blog)
- [Vlog](#vlog)
- [Events](#events)
- [News](#news)
- [Team](#team)

# Default
The default page layout will vary from site to site based on the design that has been implemented but usually consists of the following...

- [Banner](Banner) area at the top with an background image and [page title](Pages#title).
- [Breadcrumbs](Breadcrumbs) underneath the banner area
- HTML page content that is read in from the [Rich Text Editor](Pages#rich-text-editor) field from the corresponding item.
- A [Page Nav](Page-Nav) will be displayed if this page has subnavitems. The layout of the Page Nav is determined by the [Page Nav Type](Website-Settings#page-nav-type) setting in the [Website Settings](Website-Settings) collection.

**Note->** _All page types can also have extra functionality added by the developer by adding a php page corresponding with the page's [name field](Pages#name)._

# Section
The section page type allows you to create a [Page](Pages) made of [sections](Sections) of various types and content.

## Section Page Example:
- Live Example: <http://starter.modiphy.com>
- Flux Page: <http://flux.modiphy.com/site/item/196/1732#20484>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1762>


## Follow these steps to create a page of `section` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the Sections.
    - Select `Generic Items` from the [type](Flux-CMS-Basics#type) dropdown field.
    - Click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Section [default](Flux-CMS-Basics#default) fields.
    - Select the ![Gear Icon](http://flux.modiphy.com/resources/layout/default/images/icons/gear.png) on the [content field](Sections#content) and then click save.
    - if the page you are creating is in a [Landing Pages](Landing-Pages) website then click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Landing Page Section Fields [default](Flux-CMS-Basics#default).
    - Click Save on the collection.
2. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make a section page.
    - Select `section` in the [Type](Pages#type) dropdown field.
    - Select the the collection that you created in step 1 in the [Content](Pages#content) dropdown field.
    - Click Save.

**Note->** _Landing Pages have extra dedicated [default fields](Flux-CMS-Basics#defaults) that need to be added._

**Note->** _The [Home Page Sections](Basic-Collections#home-page-sections) collection in the [Basic Collection](Basic-Collections) is a collection with sections defaults since the home page usually has [sections](Sections)._

# Google Map
The Google Map page type adds a google map using the [main location](Locations#main-location) as the center, [Google Map Styles](Website-Settings#google-map-styles), and the [Google Map Zoom](Website-Settings#google-map-zoom). Each location from the [Locations](Locations) collection is added to the map using the [Map Marker](Assets#map-marker) asset. Markers are clickable opening up an info window with a clickale address.

**Note->** _If no [Map Marker](Assets#map-marker) asset is found the default google map marker is used._

## Google Map Page Example:
- Live Example: <http://starter.modiphy.com/contact>
- Flux Page: <http://flux.modiphy.com/site/item/196/1732#20501>


## Follow these steps to create a page of `google-map` type.

1. Make sure the following [Website Settings](Website-Settings) fields are filled:
    - [Google Map Styles](Website-Settings#google-map-styles)
    - [Google Map Zoom](Website-Settings#google-map-zoom)
2. Make sure there is at least one location added to the [Locations](Locations) collection with the following fields filled:
    - [Address](Locations#address)
    - [Latitude](Locations#latitude)
    - [Longitude](Locations#latitude)
    - [Google Map Url](Locations#google-map-url)
3. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make a google map page.
    - Select `google-map` in the [Type](Pages#type) dropdown field.
    - Click Save.

**Note->** _The [Content](Pages#content) field is not used because the content is loaded in from Facebook._

# Photo Gallery
The photo gallery page type allows you to create a [Page](Pages) with a photo gallery. The default behavior is to only have one collection of images. Currently thinking if we should have a *Photo Album* type for one collection and a *Photo Gallery* type for multiple collections.

## Photo Gallery Page Example:

- Live Example: <http://starter.modiphy.com/galleries/photo-gallery>
- Flux Page: <http://flux.modiphy.com/site/item/196/1732#20494>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1744>

## Follow these steps to create a page of `photo-gallery` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the photo gallery images.
    - Select `Images` from the [type](Flux-CMS-Basics#type) dropdown field.
    - Click Save on the collection.
2. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make a photo gallery page.
    - Select `photo-gallery` in the [Type](Pages#type) dropdown field.
    - Select the the collection that you created in step 1 in the [Content](Pages#content) dropdown field.
    - Click Save.

# Facebook Gallery
The Facebook Gallery page type allows you to create a [Page](Pages) with a photo gallery read in from a Facebook page. This photo gallery has a dropdown allowing you to select different albums. The dropdown is populated by all the albums associated with the facebook page.

Certain albums are ignored by default including:
    - Cover Photos
    - Mobile Uploads
    - Profile Pictures
    - Gallery

> **Note->** _The *Timeline Photos* album is included by default.  This album and any other albums can be blacklisted or whitelisted by notifying the developer._

## Facebook Gallery Page Example:
<http://starter.modiphy.com/galleries/fb-gallery>
- Live Example: <http://starter.modiphy.com/contact>
- Flux Page: <http://flux.modiphy.com/site/item/196/1732#20495>

## Follow these steps to create a page of `facebook-gallery` type.
1. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make an Facebook Gallery page.
    - Select `facebook-gallery` in the [Type](Pages#type) dropdown field.
    - Add the Facebook Page Id to the [Facebook Id](Pages#facebook-id) field.
    - Click Save.

> **Note->** _If the [Facebook Id](Pages#facebook-id) field is left blank then the [Facebook Feed Id](Website-Settings#facebook-feed-id) website settings field will be used._

> **Note->** _The [Content](Pages#content) field is not used because the content is loaded in from Facebook._

# Facebook Album
The Facebook Album page type allows you to create a [Page](Pages) that reads in a single Facebook Album

## Facebook Album Page Example:
- Live Example: <http://starter.modiphy.com/galleries/fb-album>
- Flux Page: <http://flux.modiphy.com/site/item/196/1732#20496>

## Follow these steps to create a page of `facebook-album` type.
1. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make an Facebook Gallery page.
    - Select `facebook-album` in the [Type](Pages#type) dropdown field.
    - Add the Facebook Album Id to the [Facebook Id](Pages#facebook-id) field.
    - Click Save.

> **Note->** _The [Content](Pages#content) field is not used because the content is loaded in from Facebook._

> **Note->** _Any Facebook album can be used not just albums associated with Facebook page determined by the [Facebook Feed Id](Website-Settings#facebook-feed-id) in the Website Settings collection._

# Facebook Feed
The Facebook Feed page type allows you to create a [Page](Pages) with a Facebook Feed generated by the Facebook page's timeline.

## Facebook Feed Example:
- Live Example: <http://starter.modiphy.com/galleries/fb-feed>
- Flux Page: <http://flux.modiphy.com/site/item/196/1732#20497>

## Follow these steps to create a page of `facebook-feed` type.
1. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make an Facebook Gallery page.
    - Select `facebook-feed` in the [Type](Pages#type) dropdown field.
    - Add the Facebook Page Id to the [Facebook Id](Pages#facebook-id) field.
    - Click Save.

> **Note->** _If the [Facebook Id](Pages#facebook-id) field is left blank then the [Facebook Feed Id](Website-Settings#facebook-feed-id) website settings field will be used._

> **Note->** _The [Content](Pages#content) field is not used because the content is loaded in from Facebook._

# Accordion
The accordion page type allows you to create a [Page](Pages) with an accordion with expandable items.

## Accordion Page Example:
- Live Example: <http://starter.modiphy.com/accordion>
- Flux Page: <http://flux.modiphy.com/site/item/196/1732#20485>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1761>

## Follow these steps to create a page of `accordion` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the accordion items.
    - Select `HTML Pages` from the [type](Flux-CMS-Basics#type) dropdown field.
    - Add an image field (this is optional and will be read in above the text content)
    - Select the ![Gear Icon](http://flux.modiphy.com/resources/layout/default/images/icons/gear.png) on the [image field](Sections#content) and select 'Images' and click save.
    - Click Save on the collection.
2. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make an accordion page.
    - Select `accordion` in the [Type](Pages#type) dropdown field.
    - Select the the collection that you created in step 1 in the [Content](Pages#content) dropdown field.
    - Click Save.

> **Note->** _The image field is optional._

# Blog
The blog page type allows you to create a [Page](Pages) with a blog. The blogposts will be added to an [HTML Pages]() collection with default Blog [default](Flux-CMS-Basics#default) fields. Blog post pages are automatically created from the Blog collection and given url safe [slugs](https://en.wikipedia.org/wiki/Semantic_URL#Slug) generated from the Blog Post's name field.

Example Url: `/blog/beyond-the-wall`

## Blog Page Example:
- Live Example: <http://starter.modiphy.com/blog>
- Flux Page: <http://flux.modiphy.com/site/item/196/1733#20498>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1748>

## Blog Post Default Fields

### Author
Optional string field for the blog post's author.

### Date
Publish date of the article. Used to determine whether the post is visible on the website. If the date field is not set or is set to a future date then the blog post will not be visible

### Image
Optional Image for the blog post that will be displayed on the Blog Page, Blog Post Page, and also included when sharing the page on Social Media.

### Tags
Multiline text field containing comma delimited fields.

```
Westeros, Castle Black, the-wall
```

Tags will be converted to [slug](https://en.wikipedia.org/wiki/Semantic_URL#Slug) so `the-wall`, `The Wall`, and `the wall` will all be grouped as one `the-wall` tag.


## Follow these steps to create a page of `blog` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the blog posts.
    - Select `HTML Pages` from the [type](Flux-CMS-Basics#type) dropdown field.
    - Click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Blog [default](Flux-CMS-Basics#default) fields.
    - Click Save on the collection.
2. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make a blog page.
    - Select `blog` in the [Type](Pages#type) dropdown field.
    - Select the blog posts collection that you created in step 1 in the [Content](Pages#content) dropdown field.
    - Click Save.
3. Start Adding pages to the Blog collection you created in step 1!

# Vlog
The vlog page type allows you to create a [Page](Pages) with a vlog. The vlog posts read in from a Youtube Playlist.

## Vlog Page Example:
- Live Example: <http://starter.modiphy.com/vlog>
- Flux Page: <http://flux.modiphy.com/site/item/196/1733#20502>

## Follow these steps to create a page of `vlog` type.
1. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make a vlog page.
    - Select `vlog` in the [Type](Pages#type) dropdown field.
    - Add the youtube playlist id to the [Youtube Id](Pages#youtube-id) field.
    - Click Save.

> **Note->** _If the [Youtube Id](Pages#youtube-id) field is left blank then the [Modiphy youtube playlist](https://www.youtube.com/watch?v=AjP5KtztgOA&list=PL16B23533EE0B3B41) will be used to load in the videos._

# Events
The events page type allows you to create a [Page](Pages) that displays a collection of events. The individual event pages will be added to a [Generic Items]() collection with default Events [default](Flux-CMS-Basics#default) fields. Event pages are automatically created with url safe [slugs](https://en.wikipedia.org/wiki/Semantic_URL#Slug) generated from the Event's name field.

Example Url: `/events/red-wedding`

## Events Page Example:
- Live Example: <http://starter.modiphy.com/events>
- Flux Page: <http://flux.modiphy.com/site/item/196/1733#20500>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1749>

## Event Default Fields

### Start Date
Start Date of the event. Used to determine whether the post is visible on the website. If the date field is not set or is set to a past date _(The event already happened!)_ then the event will not be visible.

### End Date
Optional End date of the event.

> **Note->** _The end date is not checked or used to determine the visiblity of the event._

### Description
HTML field that contains the description for the event.

### Image
Optional Image for the event that will be displayed on the Events Page, Event Page,  and also included when sharing the page on Social Media.

### Location Address
Optional Address Field for the location of the event. A Google Map link is automatically generated from the address provided.


## Follow these steps to create a page of `events` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the events.
    - Select `Generic Items` from the [type](Flux-CMS-Basics#type) dropdown field.
    - Click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Events [default](Flux-CMS-Basics#default) fields.
    - Click Save on the collection.
2. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make an events page.
    - Select `event` in the [Type](Pages#type) dropdown field.
    - Select the events collection that you created in step 1 in the [Content](Pages#content) dropdown field.
    - Click Save.
3. Start Adding events to the Events collection you created in step 1!


# News
The news page type allows you to create a [Page](Pages) that displays a collection of news items. The individual news pages will be added to an [HTML Pages]() collection with default News [default](Flux-CMS-Basics#default) fields. News pages are automatically created with url safe [slugs](https://en.wikipedia.org/wiki/Semantic_URL#Slug) generated from the Event's name field.

Example Url: `/news/in-the-north-the-first-direwolf-spotting-in-over-200-years`

## News Page Example:
- Live Example: <http://starter.modiphy.com/news>
- Flux Page: <http://flux.modiphy.com/site/item/196/1733#20499>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1750>

## News Default Fields

### Date
Publish date of the news item. Used to determine whether the post is visible on the website. If the date field is not set or is set to a future date then the news item will not be visible.

### Image
Optional Image for the news item that will be displayed on the News Page, News Item Page, and also included when sharing the page on Social Media.

## Follow these steps to create a page of `news` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the news items.
    - Select `HTML Pages` from the [type](Flux-CMS-Basics#type) dropdown field.
    - Click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the News [default](Flux-CMS-Basics#default) fields.
    - Click Save on the collection.
2. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make a news page.
    - Select `news` in the [Type](Pages#type) dropdown field.
    - Select the events collection that you created in step 1 in the [Content](Pages#content) dropdown field.
    - Click Save.
3. Start Adding news items to the News collection you created in step 1!


# Team
The team page type allows you to create a [Page](Pages) that displays a collection of team members, staff, or profiles in a grid separated into different groups under their corresponding heading. The individual team member pages will be added to an [HTML Pages]() collection with default Team [default](Flux-CMS-Basics#default) fields. Team member pages are automatically created with url safe [slugs](https://en.wikipedia.org/wiki/Semantic_URL#Slug) generated from the team member's name field.

Example Url: `/team/daenerys-targaryen`

## Team Page Example:
- Live Example: <http://starter.modiphy.com/team>
- Flux Page: <http://flux.modiphy.com/site/item/196/1732#20486>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1759>

## Team Member Page Example:
<http://starter.modiphy.com/team/daenerys-targaryen>


> **Note->** _This is the default implementation of a team page. Customization of fields, adding contact info fields,  and using multiple collections is possible allowing the team page to be tailored to an individual site's needs._

## Team Default Fields

### Job Title
Job Title of the team member.

### Image
Image for the team member that will be displayed on the Team Page, Team Member Page, and also included when sharing the page on Social Media.

### Group
Dropdown field that can be used to group team members is different categories such as `Executives` or `Staff`. Default implementation is to have team members grouped under their corresponding 'Group' heading.

> **Note->** _If no group is selected or if all the members are in the same group the group headings will not be shown._


## Follow these steps to create a page of `team` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the team members.
    - Select `HTML Pages` from the [type](Flux-CMS-Basics#type) dropdown field.
    - Click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Team [default](Flux-CMS-Basics#default) fields.
    - Click Save on the collection.
2. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make a team page.
    - Select `team` in the [Type](Pages#type) dropdown field.
    - Select the team collection that you created in step 1 in the [Content](Pages#content) dropdown field.
    - Click Save.
3. Start Adding team members to the team collection you created in step 1!

> **Note->** _This is the default implementation of a team page. Customization of fields, adding contact info fields,  and using multiple collections is possible allowing the team page to be tailored to an individual site's needs._
