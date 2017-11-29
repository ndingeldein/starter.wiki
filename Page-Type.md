# On This Page
- [Page Types](#page-types)
    + [Default](#default)
    + [Section](#section)
    + [Google Map](#google-map)
    + [Accordion](#accordion)

# Page Types
Listed below are the default page types that are available with sites that are created with the Starter Files. 

With each page type section you will find the following...
- A brief description
- Directions for setting up a [Page](Pages) of that [Type](Pages#type)
- A link to an example on [http://starter.modiphy.com]

> **Note** _Most of page types besides **default** require the [Content field](Pages#content) field to specify which collection contains the extra page content._

> **Note** _Custom page types can be added to sites on an individual basis._

## Default
The default page layout will vary from site to site based on the design that has been implemented but usually consists of the following...

- [Banner ](Banner) area at the top with an background image and [page title](Pages#title).
- [Breadcrumbs](Breadcrumbs) underneath the banner area
- HTML page content that is read in from the [Rich Text Editor](Pages#rich-text-editor) field from the corresponding item.
- A [Page Nav](Page-Nav) will be displayed if this page has subnavitems. The layout of the Page Nav is determined by the [Page Nav Type](Website-Settings#page-nav-type) setting in the [Website Settings](Website-Settings) collection.

## Section
The section page type allows you to create a [Page](Pages) made of [sections](Sections) of various types and content.

### Follow these steps to create a page of `section` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the Sections.
    - Select `Generic Items` from the [type](Flux-CMS-Basics#type) dropwdown field.
    - Click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Section [default](Flux-CMS-Basics#default) fields.
    - Select the ![Gear Icon](http://flux.modiphy.com/resources/layout/default/images/icons/gear.png) on the [content field](Sections#content) and then click save.
    - Click Save on the collection.
2. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make a section page.
    - Select `section` in the [Type](Pages#type) dropdown field.
    - Select the the collection that you created in step 1 in the [Content](Pages#content) dropdown field.
    - Click Save.

    **Note** _The [Home Page Sections](Basic-Collections#home-page-sections) collection in the [Basic Collection](Basic-Collections) is a collection with sections defaults since the home page usually has [sections](Sections)._

### Section Page Example:
[http://starter.modiphy.com/section]

# Google Map


# Accordion
The accordion page type allows you to create a [Page](Pages) with an accordion with expandable items.

### Follow these steps to create a page of `accordion` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the accordion items.
    - Select `HTML Pages` from the [type](Flux-CMS-Basics#type) dropwdown field.
    - Add an image field (this is optional and will be read in above the text content)
    - Select the ![Gear Icon](http://flux.modiphy.com/resources/layout/default/images/icons/gear.png) on the [image field](Sections#content) and select 'Images' and click save.
    - Click Save on the collection.
2. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make an accordion page.
    - Select `accordion` in the [Type](Pages#type) dropdown field.
    - Select the the collection that you created in step 1 in the [Content](Pages#content) dropdown field.
    - Click Save.

> **Note** _The image field is optional._

### Accordion Page Example:
[http://starter.modiphy.com/accordion]

# Photo Gallery
The photo gallery page type allows you to create a [Page](Pages) with a photo gallery. The default behavior is to only have one collection of images. Currently thinking if we should have a *Photo Album* type for one collection and a *Photo Gallery* type for multiple collections.

### Follow these steps to create a page of `photo-gallery` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the photo gallery images.
    - Select `Images` from the [type](Flux-CMS-Basics#type) dropwdown field.
    - Click Save on the collection.
2. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make an accordion page.
    - Select `photo-gallery` in the [Type](Pages#type) dropdown field.
    - Select the the collection that you created in step 1 in the [Content](Pages#content) dropdown field.
    - Click Save.


### Photo Gallery Page Example:
[http://starter.modiphy.com/photo-gallery]


# Facebook Gallery
The Facebook Gallery page type allows you to create a [Page](Pages) with a photo gallery read in from a Facebook page.

### Follow these steps to create a page of `accordion` type.
1. Create a new page or select an existing page in the [CMS](Flux-CMS-Basics#cms) that you want to make an Facebook Gallery page.
    - Select `facebook-gallery` in the [Type](Pages#type) dropdown field.
    - Add the Facebook Page Id to the [Facebook Id](Pages#facebook-id) field .
    - Click Save.

> **Note** _The [Content](Pages#content) field is not used because the content is loaded in from Facebook._

### Accordion Page Example:
[http://starter.modiphy.com/accordion]
