Listed below are the default section types that are available with sites that are created with the Starter Files. 

With each section type you will find the following...
- A brief description
- Directions for setting up a [Section](Sections) of that [Type](Sections#type)
- A link to an example on <http://starter.modiphy.com>

> **Note** _Many of the section types besides **default** require the [Content](Sections#content) field to specify which collection contains the extra section content._

> **Note** _Custom section types can be added to sites on an individual basis._

# Sections and Banners explained
Sections will have a class of `section` or `banner` depending on the type. The following table declares what class each section type has as well as whether the [image](Sections#image), [youtube id](Sections#youtube-id), and [body](Sections#body) fields are utilized.

The `banner` class is used for all the _Banner_ types and the _Hero_ types. The main difference between the two types is the titles that are used. Sections with the `section` class have `section-titles` and sections with the `banner` class use `banner-titles`.

All sections will add a [background image](Sections#bg-image) and [background image cover](#bg-image-cover) if a background image is uploaded.

You can learn more about the section [title](Sections#title) field on the [Sections](Sections) page or view the [Banner](#banner) section type for a more detailed explanation of the [Banner Title](#banner-title).

## Table
| Type | Section Class | Type Class | Can Display Image | Can Have Video | Has Body
|:---|:---:|:---:|:---:|:---:|:---:
| Default | section | is-default | yes | yes | yes
| Page HTML | section | is-page-html | no | no | no
| Image Series | section | is-image-series | yes | no | yes
| Banner | banner | is-banner | yes | yes | yes
| Banner Medium | banner | is-banner-medium | yes | yes | yes
| Banner Fullheight | banner | is-banner-fullheight | yes | yes | yes
| Hero Video | section | is-hero-video | yes | yes | yes
| Hero Image Series | banner | is-hero-image-series | yes | no | yes
| Hero Image Tag Series | banner | is-hero-image-tag-series | no | no | yes
| Hero Custom | banner | is-hero-custom | maybe | maybe | maybe

| Type | Section Class | Type Class | Can Display Image | Can Have Video | Has Body
|:---|:---:|:---:|:---:|:---:|:---:
| Image Left | section | is-image-left | yes | no | yes
| Image Right | section | is-image-right | yes | no | yes
| Image Right Series | section | is-image-right-series | no | yes | yes
| Image Left Series | section | is-image-left-series | no | yes | yes
| Facebook Feed | section | is-facebook-feed | yes | no | yes
| Facebook Album | section | is-facebook-album | yes | no | yes
| Grid 2 Column | section | is-grid-2-column | yes | no | yes
| Grid 3 Column | section | is-grid-3-column | yes | no | yes
| Grid 4 Column | section | is-grid-4-column | yes | no | yes
| Accordion | section | is-accordion | yes | no | yes
| Photo Gallery | section | is-photo-gallery | yes | no | yes
| Video Left | section | is-video-left | no | yes | yes
| Video Right | section | is-video-right | no | yes | yes

# Section Types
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


# Default
The default section has a class of `section` and `.is-default`. The `default` type is used if no type is selected in the dropdown. This type provides the blueprint for all the other section types.

## Default HTML
Example of the HTML for a [section](Sections) with the default type.

``` html

<section class="section section-1234 is-transparent is-default is-section-name view-check">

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

            <!-- if link url field is used -->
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

**Note** _On non [Landing Page](Landing-Pages) websites the default section will vary depending on the design._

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
2. Create a new section or select an existing section in the [CMS](Flux-CMS-Basics#cms) that you want to make an `image-series` page.
    - Select `image-series` in the [Type](Sections#type) dropdown field.
    - Select the the collection that you created in step 1 in the [Content](Sections#content) dropdown field.
    - Click Save.

# Banner
The `banner` type has a class of 'banner' and 'is-banner'.

## Banner HTML
The `banner` html is similar to the [default](#default) type but replacing the classes `section-` prefix with `banner-`.
<section class="section section-1234 is-transparent is-default is-section-name view-check">

``` html   
<section class="banner is-transparent section-1234 is-banner is-section-name view-check">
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
Another difference between the `section` and `banner` section class types is the padding of the section is based on the font-size of the `banner-title` and `banner-content`.

``` css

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
  padding: 1em 0;
}

```

The the padding of the `banner` will increase as the size of the `banner-title` increases. If you want to increase the padding add a `banner-content` style in the [custom css](CSS-&-Fonts#custom-css).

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
  padding: 2em 0;
}

```
This will simply double the padding of `1em` set in the normal [banner CSS](#banner-css) and will proportionally increase along with the `banner-content` and `banner-title` font size.

_Please view [BG color section field](Sections#BG-color) for a reference on how to change the background color of sections._

> **Note** _The selector uses both the `banner` and `is-medium` classes to apply the style.__

> **Note** _If the banner is the first section then a scroll arrow will be added beneath the content._

# Banner Fullheight
Banner section with class `banner`, `is-fullheight`, and `is-banner-fullheight`. This banner type will set the height to 100% of the viewport height at destop widths (1024px) and above.

## Banner Fullheight CSS
``` css

.banner.is-fullheight {
  padding: 2em 0;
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

Notice on screen sizes below 1024px the padding is set to the same as the [banenr medium css](#banner-medium-css). The breakpoint added at 1024px sets the heigth 100% of the viewport height and aligns the content verticaly.

There is actually some more CSS that is included to so fullheight sections that are the first section on the page can work with the fixed header/nav.

> **Note** _The selector uses both the `banner` and `is-fullheight` classes to apply the style._
 
> **Note** _If the banner is the first section then a scroll arrow will be added beneath the content._

# Hero Video
Coming Soon!

# Hero Image Series


# Hero Image Tag Series
# Hero Custom
# Image Left
# Image Right
# Image Right Series
# Image Left Series
# Facebook Feed
# Facebook Album
# Grid 2 Column
# Grid 3 Column
# Grid 4 Column
# Accordion
# Photo Gallery
