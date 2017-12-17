# On This Page

- [Sections and Banners explained](#section-and-banners-explained)
- [Section Types](#section-types)
- [Section Type Examples](#section-type-examples)

# Sections and Banners explained
All Sections have a class of `section` and some sections have a class of `banner` depending on the type. The following table declares which section types have the `banner` class as well as whether the [image](Sections#image), [youtube id](Sections#youtube-id), and [body](Sections#body) fields are utilized.

The `banner` class is used for all the _Banner_ types and the _Hero_ types. Sections with the `section` class have `section-titles` and sections with the `banner` class use `banner-titles`. Sections with `banner class` will have centered content on all breakpoints where other sections' content is only centered on mobile screen sizes (lesss than 768px).

**Note->** _Some non-banner sections do center the title and content. This will be specified in the reference for the sections that differ from the default implmementation._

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
| Image Left | is-image-left | yes image | no video | yes body
| Image Right | is-image-right | yes image | no video | yes body
| Image Right Series | is-image-right-series | no image | yes video | yes body
| Image Left Series | is-image-left-series | no image | yes video | yes body
| Facebook Feed | is-facebook-feed | yes image | no video | yes body
| Facebook Album | is-facebook-album | yes image | no video | yes body
| Grid 2 Column | is-grid-2-column | yes image | no video | yes body
| Grid 3 Column | is-grid-3-column | yes image | no video | yes body
| Grid 4 Column | is-grid-4-column | yes image | no video | yes body
| Accordion | is-accordion | yes image | no video | yes body
| Photo Gallery | is-photo-gallery image | yes video | no | yes body
| Video Left | is-video-left image | no | yes video | yes body
| Video Right | is-video-right image | no | yes video | yes body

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
- A brief description
- Directions for setting up a [Section](Sections) of that [Type](Sections#type)
- A link to an example on <http://starter.modiphy.com>

> **Note->** _Many of the section types besides **default** require the [Content](Sections#content) field to specify which collection contains the extra section content._

> **Note->** _Custom section types can be added to sites on an individual basis._


- [Default](#default)
- [Page HTML](#page-html)
- [Image Series](#image-series)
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


# Default
The default section has a class of `section` and `.is-default`. The `default` type is used if no type is selected in the dropdown. This type provides the blueprint for all the other section types.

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

**Note->** _On non [Landing Page](Landing-Pages) websites the default section will vary depending on the design._

# Page HTML
The `page-html` section has a class of `section` and `.is-page-html`. The `page-html` type will load the HTML from the parent [section page](Page-Type#section) [Rich Text Editor](Pages#rich-text-editor).

This section type does does utilized any of the other [Section Fields](Sections#section-fields).

# Image Series
`image-series` section has a class of `section` and `is-image-series`. The `image-series` type adds an Image Series using an *Images* collection referenced with the [content](Sections#content) field.

If used the [image](Sections#image), [title](Sections#title), and [body](Sections#body) fields will be displayed in that order similarly to the [default](#default) type.

## Follow these steps to create a section of `image-series` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Images` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option to click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Image Tag Series [default](Flux-CMS-Basics#default) fields which rotate content with the images.
    - Click Save on the collection.
2. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `image-series` section.
    - Select `image-series` in the [Type](Sections#type) dropdown field.
    - Select the the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.

# Banner
The `banner` type has a class of `section`, `banner` and `is-banner`.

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
Banner section with class `banner`, `is-fullheight`, and `is-banner-fullheight`. This banner type will set the height to 100% of the viewport height at destop widths (1024px) and above.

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
2. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `hero-image-series` section.
    - Select `hero-image-series` in the [Type](Sections#type) dropdown field.
    - Select the Images collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
3. Upload images to the Images collection you created in step 1. 


# Hero Image Tag Series
`hero-image-tag-series` section has a class of `section` and `is-hero-image-tag-series`. The `hero-image-tag-series` type adds an Image Series using an *Images* collection referenced with the [content](Sections#content) field.

If used the [image](Sections#image), [title](Sections#title), and [body](Sections#body) fields will be displayed in that order similarly to the [default](#default) type.

## Follow these steps to create a section of `hero-image-tag-series` type.
1. Create a new collection from the [main website view](Flux-CMS-Basics#creating-collections) that will contain the images.
    - Select `Images` from the [type](Flux-CMS-Basics#type) dropdown field.
    - You have the option to click on the ![Down Arrow](http://flux.modiphy.com/resources/layout/default/images/icons/arrow-down.png) to load in the Image Tag Series [default](Flux-CMS-Basics#default) fields which rotate content with the images.
    - Click Save on the collection.
2. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make a `hero-image-tag-series` section.
    - Select `hero-image-tag-series` in the [Type](Sections#type) dropdown field.
    - Select the Images collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
3. Upload images to the Images collection you created in step 1 and add content to the title, description, and link fields for each item where applicable.

# Hero Custom
Custom Banner that varies depending on the design. Usually used on the first home page section.

# Image Left
`image-left` section has a class of `section` and `is-image-left`. The `image-left` type adds an image to a column to the left using the [image](Sections#image) field.

The column content is centered vertically.

On mobile screens sizes the image is displayed above the rest of the content.

# Image Right
`image-right` section has a class of `section` and `is-image-right`. The `image-right` type adds an image to a column to the right using the [image](Sections#image) field.

The column content is centered vertically.

On mobile screens sizes the image is displayed above the rest of the content.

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
2. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `image-left-series` section.
    - Select `image-left-series` in the [Type](Sections#type) dropdown field.
    - Select the the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
3. Upload images to the Images collection you created in step 1 and add content to the title, description, and link fields for each item where applicable.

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
2. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `image-right-series` section.
    - Select `image-right-series` in the [Type](Sections#type) dropdown field.
    - Select the the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.
3. Upload images to the Images collection you created in step 1 and add content to the title, description, and link fields for each item where applicable.

# Facebook Feed
Facebook Feed

# Facebook Album
# Grid 2 Column
# Grid 3 Column
# Grid 4 Column
# Accordion
# Photo Gallery
# Column Left
# Column Right
# Video Left
# Video Right
# Video Playlist

# Section Type Examples
- [Default](#default) - <http://starter.modiphy.com/sections/default#default>
- [Page HTML](#page-html) - <http://starter.modiphy.com/sections/default#page-html>
- [Image Series](#image-series) - <http://starter.modiphy.com/sections/default#image-series>
- [Banner](#banner) - <http://starter.modiphy.com/sections/banner-hero#banner>
- [Banner Medium](#banner-medium) - <http://starter.modiphy.com/sections/banner-hero#banner-medium>
- [Banner Fullheight](#banner-fullheight) - <http://starter.modiphy.com/sections/banner-hero#banner-fullheight>
- [Hero Video](#hero-video) - <http://starter.modiphy.com/sections/banner-hero#hero-video>
- [Hero Image Series](#hero-image-series) - <http://starter.modiphy.com/sections/banner-hero#hero-image-series>
- [Hero Image Tag Series](#hero-image-tag-series) - <http://starter.modiphy.com/sections/banner-hero#hero-image-tag-series>
- [Hero Custom](#hero-custom) - No example because this depends on the design
- [Image Left](#image-left) - <http://starter.modiphy.com/sections/two-columns#image-left>
- [Image Right](#image-left) - <http://starter.modiphy.com/sections/two-columns#image-right>
- [Image Left Series](#image-left-series) - <http://starter.modiphy.com/sections/two-columns#image-left-series>
- [Image Right Series](#image-right-series) - <http://starter.modiphy.com/sections/two-columns#image-right-series>
- [Facebook Feed](#facebook-feed) - <http://starter.modiphy.com/sections/gallery#facebook-feed>
- [Facebook Album](#facebook-album) - <http://starter.modiphy.com/sections/gallery#facebook-album>
- [Grid 2 Column](#grid-2-column) - <http://starter.modiphy.com/sections/grid-columns#grid-2-column>
- [Grid 3 Column](#grid-3-column) - <http://starter.modiphy.com/sections/grid-columns#grid-3-column>
- [Grid 4 Column](#grid-4-column) - <http://starter.modiphy.com/sections/grid-columns#grid-4-column>
- [Accordion](#accordion) - <http://starter.modiphy.com/sections/default#accordion>
- [Photo Gallery](#photo-gallery) - <http://starter.modiphy.com/sections/gallery#photo-gallery>
- [Column Left](#column-left) - <http://starter.modiphy.com/sections/two-columns#column-left>
- [Column Right](#column-right) - <http://starter.modiphy.com/sections/two-columns#column-right>
- [Video Left](#video-left) - <http://starter.modiphy.com/sections/two-columns#video-left>
- [Video Right](#video-right) - <http://starter.modiphy.com/sections/two-columns#video-right>
- [Video Playlist](#video-playlist) - <http://starter.modiphy.com/sections/gallery#video-playlist>
