Listed below are the default section types that are available with sites that are created with the Starter Files. 

With each section type you will find the following...
- A brief description
- Directions for setting up a [Section](Sections) of that [Type](Sections#type)
- A link to an example on [http://starter.modiphy.com]

> **Note** _Many of the section types besides **default** require the [Content](Sections#content) field to specify which collection contains the extra section content._

> **Note** _Custom section types can be added to sites on an individual basis._

# Sections and Banners explained
Sections will have a class of `section` or `banner` depending on the type. The following table declares what class each section type has as well as wether the [image][Sections#image], [youtube id](Sections#youtube-id), and [body](Sections#body) fields are utilized.

The `banner` class is used for all the _Banner_ types and the _Hero_ types. The main difference between the two types is the titles that are used. Sections with the `section` class have `section-titles` and sections with the `banner` class use `banner-titles`.

You can learn more about the section [title](Sections#title) field on the [Sections] page or view the [Banner](#banner) section type for a more detailed explanation of the [Banner Title](#banner-title).

## Table
| Type | Section Class | Type Class | Can Display Image | Can Have Video | Has Body
|:---|:---:|:---:|:---:|:---:|:---:
| Default | section | is-default | yes | yes | yes
| Page HTML | section | is-page-html | no | no | no
| Image Series | section | is-image-series | yes | no | yes
| Banner | is-default | banner | is-banner | yes | yes | yes
| Banner Medium | banner | is-banner-medium | yes | yes | yes
| Banner Fullheight | banner | is-banner-fullheight | yes | yes | yes
| Hero Video | section | is-hero-video | yes | yes | yes
| Hero Image Series | banner | is-hero-image-series | yes | no | yes
| Hero Image Tag Series | banner | is-hero-image-tag-series | no | no | yes
| Hero Custom | banner | is-hero-custom | maybe | maybe | maybe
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
The default page has a class of `section` and `.is-default`. The `default` type is used if no type is selected in the dropdown. This type provides the blueprint for all the other section types.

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

**Note** _On non [Landing Page](Landing-Pages) websites the default section will vary depending on the design._

Consult the [Sections](Sections) page for a more detailed description on how each field is used and what styles and HTML are added for each.

# Page HTML
# Image Series
# Banner
# Banner Medium
# Banner Fullheight
# Hero Video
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
