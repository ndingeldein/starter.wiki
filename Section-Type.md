# On This Page

- [Sections and Banners explained](#section-and-banners-explained)
- [Section Types](#section-types)
- [Section Type Examples](#section-type-examples)

# Sections and Banners explained
All Sections have a class of `section` and some sections have a class of `banner` depending on the type. The following table declares which section types have the `banner` class as well as whether the [image](Sections#image), [youtube id](Sections#youtube-id), and [body](Sections#body) fields are utilized.

The `banner` class is used for all the _Banner_ types and the _Hero_ types. Sections with the `section` class have `section-titles` and sections with the `banner` class use `banner-titles`. Sections with `banner class` will have centered content on all breakpoints where other sections' content is only centered on mobile screen sizes (lesss than 768px).

> **Note->** _Some non-banner sections do center the title and content. This will be specified in the reference for the sections that differ from the default implmementation._

The top and bottom padding of a `banner` section is based on the font size of the banner title.

All sections will add a [background image](Sections#bg-image) and [background image cover](#bg-image-cover) if a background image is uploaded.

You can learn more about the section [title](Sections#title) field on the [Sections](Sections) page or view the [Banner](#banner) section type for a more detailed explanation of the [Banner Title](#banner-title).

## Section Type Tables
Each table gives the [type](Sections#type) class and specifies if each type implements the [image](Sections#image), [youtube Id](Sections#youtube-id), and [body](Sections#body) fields.

There are two tables. One for [non-banner sections](#non-banner-sections-table) and one for [banner sections](#banner-sections-table).
[The `banner` class is used for all the _Banner_ types and the _Hero_ types.

### Non-Banner Sections Table
| Type | Type Class | Can Display Image | Can Have Video | Has Body
|:---|:---:|:---:|:---:|:---:
| Default | is-default | yes image | yes video | yes body
| Page HTML | is-page-html | no image | no video | no body
| Image Series | is-image-series | yes image | no video | yes body
| Image Series | is-image-tag-series | yes image | no video | yes body
| Image Left | is-image-left | yes image | yes video | yes body
| Image Right | is-image-right | yes image | yes video | yes body
| Image Right Series | is-image-right-series | no image | yes video | yes body
| Image Left Series | is-image-left-series | no image | yes video | yes body
| Facebook Feed | is-facebook-feed | yes image | no video | yes body
| Facebook Album | is-facebook-album | yes image | no video | yes body
| Grid 2 Column | is-grid-2-column | yes image | no video | yes body
| Grid 3 Column | is-grid-3-column | yes image | no video | yes body
| Grid 4 Column | is-grid-4-column | yes image | no video | yes body
| Accordion | is-accordion | yes image | no video | yes body
| Photo Gallery | is-photo-gallery image | yes video | no video | yes body
| Video Left | is-video-left | yes image | yes video | yes body
| Video Right | is-video-right | yes image | yes video | yes body
| Video Playlist | is-video-playlist | yes image | yes video | yes body
| Reviews | is-reviews | yes image | yes video | yes body

### Banner Sections Table
| Type | Type Class | Can Display Image | Can Have Video | Has Body
|:---|:---:|:---:|:---:|:---:
| Banner | is-banner | yes image | yes video | yes body
| Banner Medium | is-banner-medium | yes image | yes video | yes body
| Banner Fullheight | is-banner-fullheight | yes image | yes video | yes body
| Hero Video | is-hero-video | yes image | yes video | yes body
| Hero Image Series | is-hero-image-series | yes image | no video | yes body
| Hero Image Tag Series | is-hero-image-tag-series | no image | no video | yes body
| Hero Custom | is-hero-custom | maybe image | maybe video | maybe body

# Section Types
Listed below are the default section types that are available with sites that are created with the Starter Files. 

With each section type you will find the following...
- A brief description. If the section type uses the [content](Sections#content) field then there will be a reference for the content collection fields.
- Directions for setting up a [Section](Sections) of that [Type](Sections#type)
- An example with the following links.
  + Link to live example on <http://starter.modiphy.com>
  + Link to the corresponding section in the [flux starter files website](http://flux.modiphy.com/admin/sites?view=196)
  + If the section type uses the [content](Sections#content) field, a link to that section's content collection.

> **Note->** _Many of the section types besides **default** require the [Content](Sections#content) field to specify which collection contains the extra section content. These content collections need to be nested underneath the corresponding page's sections collection in the [Change Website](Change-Website) view._

> **Note->** _Custom section types can be added to sites on an individual basis._


- [Default](#default)
- [Page HTML](#page-html)
- [Image Series](#image-series)
- [Image Tag Series](#image-tag-series)
- [Banner](#banner)
- [Banner Medium](#banner-medium)
- [Banner Fullheight](#banner-fullheight)
- [Hero Video](#hero-video)
- [Hero Image Series](#hero-image-series)
- [Hero Image Tag Series](#hero-image-tag-series)
- [Hero Custom](#hero-custom)
- [Image Left](#image-left)
- [Image Right](#image-left)
- [Image Right Series](#image-right-series)
- [Image Left Series](#image-left-series)
- [Facebook Feed](#facebook-feed)
- [Facebook Album](#facebook-album)
- [Grid 2 Column](#grid-2-column)
- [Grid 3 Column](#grid-3-column)
- [Grid 4 Column](#grid-4-column)
- [Accordion](#accordion)
- [Photo Gallery](#photo-gallery)
- [Column Left](#column-left)
- [Column Right](#column-right)
- [Video Left](#video-left)
- [Video Right](#video-right)
- [Video Playlist](#video-playlist)
- [Reviews](#reviews)


# Default
The default section has a class of `section` and `.is-default`. The `default` type is used if no type is selected in the dropdown. This type provides the blueprint for all the other section types.

## Follow these steps to create a section of `default` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `default` section.
    - Select `default` in the [Type](Sections#type) dropdown field.
    - Optionally add content using the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), [bg color](Sections#bg-color) and [youtube id](Sections#youtube-id) fields.
    - Click Save.

## Default Example
- Live Example: <http://starter.modiphy.com/sections/default-sections#default>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#21270>

## Default HTML
Example of the HTML for a [section](Sections) with the default type.

``` html

<section class="section section-1234 is-transparent is-default is-section-name section-1 view-check">

    <!-- if there BG Image field is used -->
    <div class="section-bg is-overlay is-bg-center is-bg-cover" style="background-image:url({{ $section->bgImage->imageUrl }});"></div>
    <div class="section-image-cover is-overlay"></div>
    <!-- end BG Image and Cover -->
    
    <div class="section-container content-container">       
        
        <!-- if Image field is used -->
        <figure class="section-figure">
            <img class="section-image" src="{{ $section->image->imageUrl }}" aria-hidden="true">
        </figure>
        <!-- end if Image is used -->


        <div class="section-content">
            <!-- if title field is used -->
                <h1 class="section-title title">
                    <span class="section-title-text section-title-text-1 is-block">
                        Title Field 1
                    </span>
                    <!-- if multiple title fields are used -->
                    <span class="section-title-text section-title-text-2 is-block">
                        Title Field 2
                    </span>
                </h1>
            <!-- end if title field is used -->          
            
            <!-- if youtube id field is used -->
                <div class="youtube-wrapper">
                    <div class="youtube-container">
                        <iframe class="youtube-video" width="560" height="315" src="https://www.youtube.com/embed/{{ $section->youtubeId }}" frameborder="0" allowfullscreen></iframe>
                    </div>
                </div>                        
            <!-- end if youtube id field is used -->          

            <!-- if body field is used -->
                <div class="section-body content">
                    {!! $section->body !!}
                </div>
            <!-- end if body field is used -->

            <!-- if link text && link url field is used -->
                <footer class="section-footer">
                    <a class="section-button button" href="{{ $section->link->url }}" target="{{ $section->link->target }}">
                        <span class="button-container">
                            <span class="button-text">{{ $section->link->text }}</span>
                        </span>
                    </a>
                </footer>
            <!-- end link url field is used -->
        </div>      
    </div>
</section>

```


Consult the [Sections](Sections) page for a more detailed description on how each field is used and what styles and HTML are added for each.

## Default Section CSS
This is the CSS that is applied to all the sections  with a `section` class.

### Section Element CSS

``` css

.section {
  position: relative;
  padding: 3rem 0;
  overflow: hidden;
}

@media screen and (max-width: 767px) {
  .section {
    text-align: center;
  }
}

@media screen and (min-width: 768px) {
  .section {
    padding: 4rem 0;
  }
}

@media screen and (min-width: 1024px) {
  .section {
    padding: 5rem 0;
  }
}

```

If you notice there are only styles for the top and bottom padding gradually increasing with the screen size along with the the sections' having a `text-align: center` on mobile screen sizes.

_Please view the [Sections](Sections) to see whether the `section` or `banner` class is used for specific sections._

### Section BG Image
View the [BG Image field](Sections#BG-Image) reference on the [Sections](Sections) page.

> **Note->** _On non [Landing Page](Landing-Pages) websites the default section will vary depending on the design._

# Page HTML
The `page-html` section has a class of `section` and `is-page-html`. The `page-html` type will load the HTML from the parent [section page](Page-Type#section) [Rich Text Editor](Pages#rich-text-editor).

This section type does does utilize any of the other [Section Fields](Sections#section-fields).

## Follow these steps to create a section of `page-html` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `page-html` section.
    - Select `page-html` in the [Type](Sections#type) dropdown field.
    - Click Save.
2. Add content to the [section page's](Page-Type#section) [Rich Text Editor](Pages#rich-text-editor).

## Page HTML Example
- Live Example: <http://starter.modiphy.com/sections/default-sections#page-html>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#21271>

# Image Series
`image-series` section has a class of `section` and `is-image-series`. The `image-series` type adds an Image Series using an *Images* collection referenced with the [content](Sections#content) field.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

Will display the corresponding item content below the image carousel.

## Follow these steps to create a section of `image-series` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Images` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option to click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Image Tag Series [default](Flux-CMS-Basics#default) fields which rotate content with the images. Displayed below the image carousel.
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `image-series` section.
    - Select `image-series` in the [Type](Sections#type) dropdown field.
    - Select the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Add content to the Images collection from step 1.

## Image Series Example
- Live Example: <http://starter.modiphy.com/sections/default-sections#image-series>>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#21272>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1887>

# Image Tag Series
`image-tag-series` section has a class of `section` and `is-image-tag-series`. The `image-tag-series` type adds an Image Series using an *Images* collection referenced with the [content](Sections#content) field.

This is identical to the [Image Series](#image-series) section type except the content for each item is displayed on top of each image instead of below the image carousel.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

Will display the corresponding item content within the image carousel.

## Follow these steps to create a section of `image-tag-series` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Images` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option to click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Image Tag Series [default](Flux-CMS-Basics#default) fields which rotate content with the images. Displayed within the image carousel.
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `image-tag-series` section.
    - Select `image-tag-series` in the [Type](Sections#type) dropdown field.
    - Select the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Add content to the Images collection from step 1.

## Image Tag Series Example
- Live Example: <http://starter.modiphy.com/sections/default-sections#image-tag-series>>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#22810>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#2078>

# Banner
The `banner` type has a class of `section`, `banner` and `is-banner`. Adds a banner section with the centered content on all screen sizes.

## Follow these steps to create a section of `banner` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `banner` section.
    - Select `banner` in the [Type](Sections#type) dropdown field.
    - Optionally add content using the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), [bg color](Sections#bg-color) and [youtube id](Sections#youtube-id) fields.
    - Click Save.

## Banner Example
- Live Example: <http://starter.modiphy.com/sections/banner-hero#banner>
- Flux Section: <http://flux.modiphy.com/site/item/196/1883#21286>

## Banner HTML
The `banner` html is similar to the [default](#default) type but replacing the classes `section-` prefix with `banner-`.

``` html   
<section class="section banner is-transparent section-1234 is-banner is-section-name section-1 view-check">
    <!-- if there BG Image field is used -->
    <div class="banner-bg is-overlay is-bg-center is-bg-cover" style="background-image:url({{ $section->bgImage->imageUrl }});"></div>
    <div class="banner-image-cover is-overlay"></div>
    <!-- end BG Image and Cover -->
    
    <div class="banner-content has-text-centered">     
        <div class="container">

            <!-- if Image field is used -->
            <figure class="section-figure">
                <img class="section-image" src="{{ $section->image->imageUrl }}" aria-hidden="true">
            </figure>
            <!-- end if Image is used -->


            <div class="banner-content">
                <!-- if title field is used -->
                    <h1 class="banner-title title">
                        <span class="banner-title-text banner-title-text-1 is-block">
                            Title Field 1
                        </span>
                        <!-- if multiple title fields are used -->
                        <span class="banner-title-text banner-title-text-2 is-block">
                            Title Field 2
                        </span>
                    </h1>
                <!-- end if title field is used -->          
                
                <!-- if youtube id field is used -->
                    <div class="youtube-wrapper">
                        <div class="youtube-container">
                            <iframe class="youtube-video" width="560" height="315" src="https://www.youtube.com/embed/{{ $section->youtubeId }}" frameborder="0" allowfullscreen></iframe>
                        </div>
                    </div>                        
                <!-- end if youtube id field is used -->          

                <!-- if body field is used -->
                    <div class="banner-body content">
                        {!! $section->body !!}
                    </div>
                <!-- end if body field is used -->

                <!-- if link url field is used -->
                    <footer class="banner-footer">
                        <a class="section-button banner-button button" href="{{ $section->link->url }}" target="{{ $section->link->target }}">
                            <span class="button-container">
                                <span class="button-text">{{ $section->link->text }}</span>
                            </span>
                        </a>
                    </footer>
                <!-- end link url field is used -->
            </div>
        </div>
    </div>
</section>
```

Notice the `section-figure` and `section-image` classes stay the same and that the [button](Button) has both the `section-button` and `banner-button` classes.


## Banner CSS
Another difference between `banner` section class types is the padding of the section is based on the font-size of the `banner-title` and `banner-content`.

``` css

// resets the padding on banner sections
.banner.section {
  padding: 0;
}

.banner-title, .banner-content {
  font-size: 2rem;
}

@media screen and (min-width: 768px) {
  .banner-title, .banner-content {
    font-size: 3rem;
  }
}

@media screen and (min-width: 1024px) {
  .banner-title, .banner-content {
    font-size: 4.5rem;
  }
}

.banner-content {
  padding: 1.25em 0;
}

.banner-title {
  line-height: 1em;
  text-transform: uppercase;
}

.is-primary .banner-title, .is-secondary .banner-title, .is-tertiary .banner-title {
  color: inherit;
}

.banner-title:not(:last-child) {
  margin-bottom: 0.125em;
}

```

The padding of the `banner` will increase as the size of the `banner-title` increases. Applying the padding on the `banner-content` element instead of the `banner-title` allows for more design customization.

If you want to increase the size of the `banner-title` then you should add styles for both the `banner-title` and `banner-content` in the [custom css](CSS-&-Fonts#custom-css).

_Please view [Section Title](Sections#title-css) and [Section BG Color](Sections#bg-color) for a reference on how the color styles are applied._

``` css

.banner-title, .banner-content {
  font-size: 3rem;
}

@media screen and (min-width: 768px) {
  .banner-title, .banner-content {
    font-size: 5rem;
  }
}

@media screen and (min-width: 1024px) {
  .banner-title, .banner-content {
    font-size: 6rem;
  }
}

```

If you want to increase the padding add a `banner-content` style in the [custom css](CSS-&-Fonts#custom-css).

``` css

.banner-content {
  padding: 2em 0;
}

```

# Banner Medium
Banner section with class `banner`, `is-medium`, and `is-banner-medium`.

Identical to [banner](Sections#banner) section type except `banner-content` and `banner-title` top and bottom padding is increased from 1.25em to 3em.

If the the first section is a [banner-medium](Sections#banner-medium) section then a [scroll down arrow](Assets#scroll-arrow) will be added.

## Follow these steps to create a section of `banner-medium` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `banner-medium` section.
    - Select `banner-medium` in the [Type](Sections#type) dropdown field.
    - Optionally add content using the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), [bg color](Sections#bg-color) and [youtube id](Sections#youtube-id) fields.
    - Click Save.

## Banner Medium Example
- Live Example: <http://starter.modiphy.com/sections/banner-hero#banner-medium>
- Flux Section: <http://flux.modiphy.com/site/item/196/1883#21287>

## Banner Medium CSS
``` css

.banner.is-medium .banner-content {
  padding: 3em 0;
}

```
This will simply increase the padding to `3em` from `1.25em` set in the normal [banner CSS](#banner-css) and will proportionally increase along with the `banner-content` and `banner-title` font size.

_Please view [BG color section field](Sections#BG-color) for a reference on how to change the background color of sections._

> **Note->** _The selector uses both the `banner` and `is-medium` classes to apply the style.__

> **Note->** _If the banner is the first section then a scroll arrow will be added beneath the content._

# Banner Fullheight
Banner section with class `banner`, `is-fullheight`, and `is-banner-fullheight`.

Identical to [banner-medium](Sections#banner-medium) section type except height of banner is set to 100% of the viewport height on screens 1024px wide and above. The content is centered vertically.

On screen sizes less that 1024px the banner has a top and bottom padding of `3em`, the same as the the [banner-medium](Sections#banner-medium) section type.

Like the [banner-medium](Sections#banner-medium) section type if this is the first section then a [scroll down arrow](Assets#scroll-arrow) will be added.


## Follow these steps to create a section of `banner-fullheight` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `banner-fullheight` section.
    - Select `banner-fullheight` in the [Type](Sections#type) dropdown field.
    - Optionally add content using the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), [bg color](Sections#bg-color) and [youtube id](Sections#youtube-id) fields.
    - Click Save.

## Banner Fullheight Example
- Live Example: <http://starter.modiphy.com/sections/banner-hero#banner-fullheight>>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#21288>

## Banner Fullheight CSS
``` css

.banner.is-fullheight .banner-content {
  padding: 3em 0;
}

@media screen and (min-width: 1024px) {
  .banner.is-fullheight {
    height: 100vh;
    padding: 0;
    display: -webkit-box;
    display: -ms-flexbox;
    display: flex;
    -webkit-box-align: center;
        -ms-flex-align: center;
            align-items: center;
  }
}

```

Notice on screen sizes below 1024px the padding is set to the same as the [banner medium css](#banner-medium-css). The breakpoint added at 1024px sets the heigth 100% of the viewport height and aligns the content verticaly.

There is actually some more CSS that is included to so fullheight sections that are the first section on the page can work with the fixed header/nav.

> **Note->** _The selector uses both the `banner` and `is-fullheight` classes to apply the style._
 
> **Note->** _If the banner is the first section then a scroll arrow will be added beneath the content._

# Hero Video
Coming Soon!

# Hero Image Series
`hero-image-series` section has a class of `section` and `is-hero-image-series`. The `hero-image-series` type adds an Image Series using an *Images* collection referenced with the [content](Sections#content) field.

If used the [image](Sections#image), [title](Sections#title), and [body](Sections#body) fields will be displayed in that order similarly to the [default](#default) type.

## Follow these steps to create a section of `hero-image-series` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Images` from the [type](Flux-CMS-Basics#type) dropdown field.    
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `hero-image-series` section.
    - Select `hero-image-series` in the [Type](Sections#type) dropdown field.
    - Select the Images collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Upload images to the Images collection you created in step 1. 

## Hero Image Series Example
- Live Example: <http://starter.modiphy.com/sections/banner-hero#hero-image-series>
- Flux Section: <http://flux.modiphy.com/site/item/196/1883#21289>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1889>

# Hero Image Tag Series
`hero-image-tag-series` section has a class of `section` and `is-hero-image-tag-series`. The `hero-image-tag-series` type adds an Image Series using an *Images* collection referenced with the [content](Sections#content) field.

If used the [image](Sections#image), [title](Sections#title), and [body](Sections#body) fields will be displayed in that order similarly to the [default](#default) type.

## Follow these steps to create a section of `hero-image-tag-series` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Images` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option to click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Image Tag Series [default](Flux-CMS-Basics#default) fields which rotate content with the images.
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `hero-image-tag-series` section.
    - Select `hero-image-tag-series` in the [Type](Sections#type) dropdown field.
    - Select the Images collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Upload images to the Images collection you created in step 1 and add content to the title, description, and link fields for each item where applicable.

## Hero Image Tag Series Example
- Live Example: <http://starter.modiphy.com/sections/banner-hero#hero-image-tag-series>
- Flux Section: <http://flux.modiphy.com/site/item/196/1883#21290>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1890>

# Hero Custom
Custom Banner that varies depending on the design. Usually used on the first home page section.

# Image Left
`image-left` section has a class of `section` and `is-image-left`. The `image-left` type adds an image to a column to the left using the [image](Sections#image) field.

The column content is centered vertically.

On mobile screens sizes the image is displayed above the rest of the content.

## Follow these steps to create a section of `image-left` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `image-left` section.
    - Select `image-left` in the [Type](Sections#type) dropdown field.
    - Add an image to the [image](Sections#image) field.
    - Click Save.

## Image Left Example
- Live Example: <http://starter.modiphy.com/sections/two-columns#image-left>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21293>

# Image Right
`image-right` section has a class of `section` and `is-image-right`. The `image-right` type adds an image to a column to the right using the [image](Sections#image) field.

The column content is centered vertically.

On mobile screens sizes the image is displayed above the rest of the content.

## Follow these steps to create a section of `image-right` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `image-right` section.
    - Select `image-right` in the [Type](Sections#type) dropdown field.
    - Add an image to the [image](Sections#image) field.
    - Click Save.

## Image Right Example
- Live Example: <http://starter.modiphy.com/sections/two-columns#image-right>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21297>

# Image Left Series
`is-image-left-series` section has a class of `section` and `is-image-left-series`. The `is-image-left-series` type adds an Image Series using an *Images* collection referenced with the [content](Sections#content) field. The image series is added in a column to the left.

The column content is centered vertically.

On mobile screens sizes the image series is displayed above the rest of the content.

If used the [image](Sections#image), [title](Sections#title), and [body](Sections#body) fields will be displayed in that order similarly to the [default](#default) type.

## Follow these steps to create a section of `image-left-series` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Images` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option to click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Image Tag Series [default](Flux-CMS-Basics#default) fields which rotate content with the images.
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `image-left-series` section.
    - Select `image-left-series` in the [Type](Sections#type) dropdown field.
    - Select the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Upload images to the Images collection you created in step 1 and add content to the title, description, and link fields for each item where applicable.

## Image Left Series Example
- Live Example: <http://starter.modiphy.com/sections/two-columns#image-left-series>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21294>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1892>

# Image Right Series
`is-image-right-series` section has a class of `section` and `is-image-right-series`. The `is-image-right-series` type adds an Image Series using an *Images* collection referenced with the [content](Sections#content) field. The image series is added in a column to the right.

The column content is centered vertically.

On mobile screens sizes the image series is displayed above the rest of the content.

If used the [image](Sections#image), [title](Sections#title), and [body](Sections#body) fields will be displayed in that order similarly to the [default](#default) type.

## Follow these steps to create a section of `image-right-series` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Images` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option to click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Image Tag Series [default](Flux-CMS-Basics#default) fields which rotate content with the images.
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `image-right-series` section.
    - Select `image-right-series` in the [Type](Sections#type) dropdown field.
    - Select the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Upload images to the Images collection you created in step 1 and add content to the title, description, and link fields for each item where applicable.

## Image Right Series Example
- Live Example: <http://starter.modiphy.com/sections/two-columns#image-right-series>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21297>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1891>

# Facebook Feed
The `facebook-feed` section has a class of `section` and `is-facebook-feed`.

Uses the [Facebook Id](Sections#facebook-id) field to display the timeline of a Facebook page in a multiline grid. If left blank the [Facebook Feed Id](Website-Settings#facebook-feed-id) field in the [Settings](Website-Settings) collection will be used. If a Facebook post does not have an image the [default](Banner-Images#implementation) image in the [Banner Images](Banner-Images) collection will be used.

Default number of posts shown is 6.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

## Follow these steps to create a section of `facebook-feed` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `facebook-feed` section.
    - Select `facebook-feed` in the [Type](Sections#type) dropdown field.
    - Enter a valid Facebook Page Id in the [Facebook Id](Sections#facebook-id) field.
    - Click Save.

## Facebook Feed Example
- Live Example: <http://starter.modiphy.com/sections/gallery#facebook-feed>
- Flux Section: <http://flux.modiphy.com/site/item/196/1886#21329>

# Facebook Album
The `facebook-album` section has a class of `section` and `is-facebook-album`.

Uses the [Facebook Id](Sections#facebook-id) field to display a Facebook album in a multiline grid. If left blank then a default section will be used instead. Images are clickable to view the full image in a modal overlay.

Default photo limit is 12.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

## Follow these steps to create a section of `facebook-album` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `facebook-album` section.
    - Select `facebook-album` in the [Type](Sections#type) dropdown field.
    - Enter a valid Facebook Album Id in the [Facebook Id](Sections#facebook-id) field.
    - Click Save.

## Facebook Album Example
- Live Example: <http://starter.modiphy.com/sections/gallery#facebook-album>
- Flux Section: <http://flux.modiphy.com/site/item/196/1886#21332>

# Grid 2 Column
The `grid-2-column` section has a class of `section` and `is-grid-2-column`.

Multiline two column grid. Columns are added at 1024px width.

[Content](Sections#content) field is used to select a **Generic Items** collection with the **Default Collection** default which adds optional **image**, **description**, and **link** fields. Items use the `item`, `item-title`, `item-figure`, `item-image`, `item-description`, `item-button` classes.

Content is centered by default.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

## Follow these steps to create a section of `grid-2-column` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Generic Items` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option to click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Default Collection [default](Flux-CMS-Basics#default) fields including an **image**, **description**, and **link**.
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `grid-2-column` section.
    - Select `grid-2-column` in the [Type](Sections#type) dropdown field.
    - Select the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Add items to the Generic Items collection you created in step 1 and add content to the **image**, **description**, and **link** fields for each item where applicable.

## Grid 2 Column Example
- Flux Section: <http://flux.modiphy.com/site/item/196/1885#21325>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1893>

# Grid 3 Column
The `grid-3-column` section has a class of `section` and `is-grid-3-column`.

Multiline 3 column grid. Columns are added at 1024px width.

[Content](Sections#content) field is used to select a **Generic Items** collection with the **Default Collection** default which adds optional **image**, **description**, and **link** fields. Items use the `item`, `item-title`, `item-figure`, `item-image`, `item-description`, `item-button` classes.

Content is centered by default.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

## Follow these steps to create a section of `grid-3-column` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Generic Items` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option to click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Default Collection [default](Flux-CMS-Basics#default) fields including an **image**, **description**, and **link**.
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `grid-3-column` section.
    - Select `grid-3-column` in the [Type](Sections#type) dropdown field.
    - Select the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Add items to the Generic Items collection you created in step 1 and add content to the **image**, **description**, and **link** fields for each item where applicable.

## Grid 3 Column Example
- Live Example: <http://starter.modiphy.com/sections/grid-columns#grid-3-column>
- Flux Section: <http://flux.modiphy.com/site/item/196/1885#21326>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1894>

# Grid 4 Column
The `grid-4-column` section has a class of `section` and `is-grid-4-column`.

Multiline 4 column grid. Two Column grid at 768px. Four column grid at 1024px.

[Content](Sections#content) field is used to select a **Generic Items** collection with the **Default Collection** default which adds optional **image**, **description**, and **link** fields. Items use the `item`, `item-title`, `item-figure`, `item-image`, `item-description`, `item-button` classes.

Content is centered by default.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

## Follow these steps to create a section of `grid-4-column` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Generic Items` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option to click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Default Collection [default](Flux-CMS-Basics#default) fields including an **image**, **description**, and **link**.
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `grid-4-column` section.
    - Select `grid-4-column` in the [Type](Sections#type) dropdown field.
    - Select the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Add items to the Generic Items collection you created in step 1 and add content to the **image**, **description**, and **link** fields for each item where applicable.

## Grid 4 Column Example
- Live Example: <http://starter.modiphy.com/sections/grid-columns#grid-4-column>
- Flux Section: <http://flux.modiphy.com/site/item/196/1885#21327>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1895>

# Accordion
The `accordion` section has a class of `section` and `is-accordion`.

[Content](Sections#content) field is used to select an **HTML Pages** collection to display an accordion with collapsable content. The **HTML Pages** collection can optionally have an **image** field which is loaded above the HTML content for each item.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

## Follow these steps to create a section of `accordion` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `HTML Pages` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option to add an Image field.
      + Add a field with a name of `Image`.
      + Select `File` from the **Type** dropdown.
      + Click on the ![Gear Icon](http://flux.modiphy.com/resources/layout/default/images/icons/gear.png) on the field you just created.
      + Select `Images` from the dropdown.
      + Click Save.
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `accordion` section.
    - Select `accordion` in the [Type](Sections#type) dropdown field.
    - Select the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Add pages to the HTML Pages collection you created in step 1 and add content to the [Rich Text Editor](Pages#rich-text-editor) and **Image** field where applicable.

## Accordion Example
- Live Example: <http://starter.modiphy.com/sections/default-sections#accordion>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#21273>
- Flux Content Collection <http://flux.modiphy.com/site/manage/196#1888>

# Photo Gallery
The `photo-gallery` section has a class of `section` and `is-photo-gallery`.

Photo Gallery is displayed in multiline grid. Images are clickable to view full sized image in a modal overlay.

[Content](Sections#content) field is used to select an Images collection.  Optionally a caption field can be added to the Images Collection. Captions appear on rollover by default.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

## Follow these steps to create a section of `photo-gallery` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Images` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option of adding a Single Line String field with a name of `caption`.    
      + Add a field with a name of `Caption`.
      + Select `String (Single Line)` from the `Type` dropdown.
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `photo-gallery` section.
    - Select `photo-gallery` in the [Type](Sections#type) dropdown field.
    - Select the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Upload images to the Images collection you created in step 1 and add content to the `caption` field where applicable.

## Photo Gallery Example
- Live Example: <http://starter.modiphy.com/sections/gallery#photo-gallery>
- Flux Section: <http://flux.modiphy.com/site/item/196/1886#21328>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1896>

# Column Left
The `column-left` section has a class of `section` and `is-column-left`.

Displays [Extra Body](Sections#extra-body) field content in a column on the left and other section content to a column on the right. On mobile screen sizes the [Extra Body](Sections#extra-body) field content is shown above the other section content.

Content is aligned to the top unlike other [column sections](#column-sections) which the content is centered vertically by default.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), [bg color](Sections#bg-color) and [youtube id](Sections#youtube-id) fields.

## Follow these steps to create a section of `column-left` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `column-left` section.
    - Select `column-left` in the [Type](Sections#type) dropdown field.
    - Add content to the [Extra Body](Sections#extra-body) field.
    - Click Save.

## Column Left Example
- Live Example: <http://starter.modiphy.com/sections/two-columns#column-left>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21292>

# Column Right
The `column-right` section has a class of `section` and `is-column-right`.

Displays [Extra Body](Sections#extra-body) field content in a column on the right and other section content to a column on the left. On mobile screen sizes the [Extra Body](Sections#extra-body) field content is shown above the other section content.

Content is aligned to the top unlike other [column sections](#column-sections) which the content is centered vertically by default.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), [bg color](Sections#bg-color) and [youtube id](Sections#youtube-id) fields.

## Follow these steps to create a section of `column-right` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `column-right` section.
    - Select `column-right` in the [Type](Sections#type) dropdown field.
    - Add content to the [Extra Body](Sections#extra-body) field.
    - Click Save.

## Column Right Example
- Live Example: <http://starter.modiphy.com/sections/two-columns#column-right>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21296>

# Video Left
The `video-left` section has a class of `section` and `is-video-left`.

Uses the [Youtube Id](Sections#youtube-id) field to display a Youtube Video Embed in a column on the left and other section content to a column on the right. On mobile screen sizes the Youtube Video Embed is shown above the other section content.

The column content is centered vertically.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

## Follow these steps to create a section of `video-left` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `video-left` section.
    - Select `video-left` in the [Type](Sections#type) dropdown field.
    - Add valid Youtube Video Id to the [Youtube Id](Sections#youtube-id) field.
    - Click Save.

## Video Left Example
- Live Example: <http://starter.modiphy.com/sections/two-columns#video-left>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21295>

# Video Right
The `video-right` section has a class of `section` and `is-video-right`.

Uses the [Youtube Id](Sections#youtube-id) field to display a Youtube Video Embed in a column on the right and other section content to a column on the left. On mobile screen sizes the Youtube Video Embed is shown above the other section content.

The column content is centered vertically.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

## Follow these steps to create a section of `video-right` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `video-right` section.
    - Select `video-right` in the [Type](Sections#type) dropdown field.
    - Add valid Youtube Video Id to the [Youtube Id](Sections#youtube-id) field.
    - Click Save.

## Video Right Example
- Live Example: <http://starter.modiphy.com/sections/two-columns#video-right>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21299>

# Video Playlist
The `video-playlist` section has a class of `section` and `is-video-playlist`.

[Youtube Id](Sections#youtube-id) field is used to display a multiline grid of youtube video embeds. [Youtube Id](Sections#youtube-id) should be set to a Youtube playlist id.

Maximum 12 videos will be shown by default.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), and [bg color](Sections#bg-color) fields.

## Follow these steps to create a section of `video-playlist` type.
1. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `video-playlist` section.
    - Select `video-playlist` in the [Type](Sections#type) dropdown field.
    - Enter a valid Facebook Playlist Id in the [Youtube Id](Sections#youtube-id) field.
    - Click Save.

## Video Playlist Example
- Live Example: <http://starter.modiphy.com/sections/gallery#video-playlist>
- Flux Section: <http://flux.modiphy.com/site/item/196/1886#21331>

# Reviews
The `reviews` section has a class of `section` and `is-reviews`.

[Content](Sections#content) field is used to select a **Generic Items** collection to display a carousel of reviews. The **Generic Items** uses the Reviews/Testimonials collection default to optionally have an image, organization, review rating, and review body.

Optionally uses the [title](Sections#title), [body](Sections#body), [link text](Sections#body), [link url](Sections#body), [link target](Sections#body), [image](Sections#body), [bg image](Sections#body), [bg color](Sections#bg-color), and [Youtube Id](Sections#youtube-id) fields.

## Follow these steps to create a section of `reviews` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Generic Items` from the [type](Flux-CMS-Basics#type) dropdown field.
    - Click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Reviews/Testimonials [default](Flux-CMS-Basics#default) fields.
    - Click Save on the collection.
2. Nest the new collection from step 1 underneath the corresponding page's section collection in the [Change Website](Change-Website) view.
3. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `reviews` section.
    - Select `reviews` in the [Type](Sections#type) dropdown field.
    - Select the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
4. Add items to the Generic Items collection you created in step 1 and add content to the image, organization, review rating, and review body fields where applicable.

## Reviews Example
- Live Example: <http://starter.modiphy.com/sections/default-sections#reviews>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#22805>
- Flux Content Collection <http://flux.modiphy.com/site/manage/196#2077>

# Section Type Examples

- [Default](#default-1)
- [Page HTML](#page-html-1)
- [Image Series](#image-series-1)
- [Image Tag Series](#image-tag-series-1)
- [Banner](#banner-1)
- [Banner Medium](#banner-medium-1)
- [Banner Fullheight](#banner-fullheight-1)
- [Hero Video](#hero-video-1)
- [Hero Image Series](#hero-image-series-1)
- [Hero Image Tag Series](#hero-image-tag-series-1)
- [Hero Custom](#hero-custom-1)
- [Image Left](#image-left-1)
- [Image Right](#image-left-1)
- [Image Right Series](#image-right-series-1)
- [Image Left Series](#image-left-series-1)
- [Facebook Feed](#facebook-feed-1)
- [Facebook Album](#facebook-album-1)
- [Grid 2 Column](#grid-2-column-1)
- [Grid 3 Column](#grid-3-column-1)
- [Grid 4 Column](#grid-4-column-1)
- [Accordion](#accordion-1)
- [Photo Gallery](#photo-gallery-1)
- [Column Left](#column-left-1)
- [Column Right](#column-right-1)
- [Video Left](#video-left-1)
- [Video Right](#video-right-1)
- [Video Playlist](#video-playlist-1)
- [Reviews](#reviews-1)

## Default

- Live Example: <http://starter.modiphy.com/sections/default-sections#default>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#21270>

## Page HTML
- Live Example: <http://starter.modiphy.com/sections/default-sections#page-html>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#21271>


## Image Series
- Live Example: <http://starter.modiphy.com/sections/default-sections#image-series>>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#21272>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1887>

## Image Tag Series
- Live Example: <http://starter.modiphy.com/sections/default-sections#image-tag-series>>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#22810>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#2078>

## Banner

- Live Example: <http://starter.modiphy.com/sections/banner-hero#banner>
- Flux Section: <http://flux.modiphy.com/site/item/196/1883#21286>

## Banner Medium

- Live Example: <http://starter.modiphy.com/sections/banner-hero#banner-medium>
- Flux Section: <http://flux.modiphy.com/site/item/196/1883#21287>

## Banner Fullheight

- Live Example: <http://starter.modiphy.com/sections/banner-hero#banner-fullheight>>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#21288>

## Hero Video
Coming Soon!

## Hero Image Series
- Live Example: <http://starter.modiphy.com/sections/banner-hero#hero-image-series>
- Flux Section: <http://flux.modiphy.com/site/item/196/1883#21289>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1889>

## Hero Image Tag Series
- Live Example: <http://starter.modiphy.com/sections/banner-hero#hero-image-tag-series>
- Flux Section: <http://flux.modiphy.com/site/item/196/1883#21290>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1890>

## Hero Custom
This does not have an example because it changes for each website based on the design.

## Image Left
- Live Example: <http://starter.modiphy.com/sections/two-columns#image-left>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21293>

## Image Right
- Live Example: <http://starter.modiphy.com/sections/two-columns#image-right>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21297>

## Image Left Series
- Live Example: <http://starter.modiphy.com/sections/two-columns#image-left-series>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21294>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1892>

## Image Right Series
- Live Example: <http://starter.modiphy.com/sections/two-columns#image-right-series>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21297>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1891>

## Facebook Feed
- Live Example: <http://starter.modiphy.com/sections/gallery#facebook-feed>
- Flux Section: <http://flux.modiphy.com/site/item/196/1886#21329>

## Facebook Album
- Live Example: <http://starter.modiphy.com/sections/gallery#facebook-album>
- Flux Section: <http://flux.modiphy.com/site/item/196/1886#21332>

## Grid 2 Column
- Live Example: <http://starter.modiphy.com/sections/grid-columns#grid-2-column>
- Flux Section: <http://flux.modiphy.com/site/item/196/1885#21325>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1893>

## Grid 3 Column
- Live Example: <http://starter.modiphy.com/sections/grid-columns#grid-3-column>
- Flux Section: <http://flux.modiphy.com/site/item/196/1885#21326>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1894>

## Grid 4 Column
- Live Example: <http://starter.modiphy.com/sections/grid-columns#grid-4-column>
- Flux Section: <http://flux.modiphy.com/site/item/196/1885#21327>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1895>

## Accordion
- Live Example: <http://starter.modiphy.com/sections/default-sections#accordion>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#21273>
- Flux Content Collection <http://flux.modiphy.com/site/manage/196#1888>

## Photo Gallery
- Live Example: <http://starter.modiphy.com/sections/gallery#photo-gallery>
- Flux Section: <http://flux.modiphy.com/site/item/196/1886#21328>
- Flux Content Collection: <http://flux.modiphy.com/site/manage/196#1896>

## Column Left
- Live Example: <http://starter.modiphy.com/sections/two-columns#column-left>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21292>

## Column Right
- Live Example: <http://starter.modiphy.com/sections/two-columns#column-right>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21296>

## Video Left
- Live Example: <http://starter.modiphy.com/sections/two-columns#video-left>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21295>

## Video Right
- Live Example: <http://starter.modiphy.com/sections/two-columns#video-right>
- Flux Section: <http://flux.modiphy.com/site/item/196/1884#21299>

## Video Playlist
- Live Example: <http://starter.modiphy.com/sections/gallery#video-playlist>
- Flux Section: <http://flux.modiphy.com/site/item/196/1886#21331>

## Reviews
- Live Example: <http://starter.modiphy.com/sections/default-sections#reviews>
- Flux Section: <http://flux.modiphy.com/site/item/196/1882#22805>
- Flux Content Collection <http://flux.modiphy.com/site/manage/196#2077>
