This page contains a reference for all the [default](Flux-CMS-Basics#defaults) section fields.

Steps to create a [section page](Page-Type#section) can be found [here](Page-Type#Follow-these-steps-to-create-a-page-of-section-type).

Sections either have a `section` or `banner` class depending on the [Section Type](Section-Type). This affects the type of [title](#title) that is used as well as various [class names](#section-classes) applied to the section elements.

_Please view the [Section Type tables](Section-Type#section-type-tables) to see whether the `banner` class is used for specific sections._

There is an example of the a section page at <http://starter.modiphy.com>. You can view the flux collection the example is using [here](http://flux.modiphy.com/site/manage/196#1762).

# On This Page
- [Section Classes](#section-classes)
- [Section Fields](#section-fields)    
    - [Name](#name)
    - [Active](#active)
    - [Type](#type)
    - [Content](#content)
    - [Title](#title)
    - [Body](#body)
    - [Link Text](#link-text)
    - [Link Url](#link-url)
    - [Link Target](#link-target)
    - [Image](#image)
    - [BG Image](#bg-image)
    - [BG Color](#bg-color)
    - [Facebook Id](#facebook-id)
    - [Youtube Id](#youtube-id)
    - [Responsive Helper](#responsive-helper)
    - [Extra Body](#extra-body)

# Section Classes

Example `<section>` element and all its classes. Below you will find an explanation of each.
```html

<section class="section section-1234 is-transparent is-default is-section-name section-1 view-check">

```

- `section` - applied to all sections. [Section Element CSS](Section-Type#section-element-css)
- `section-1234` - class applied based on flux item id.
- `is-transparent` - [BG Color](#bg-color).
- `is-default` - [Type](#type).
- `is-section-name` - [Name](#name) field name is converted to a slug and prepended with `is-`.
- `is-section-1` - the index of the section. Unless the [page](Page) has the [Hide Banner field](Pages#hide-banner) checked then the first section will have `is-section-2`.
- `view-check` - class used by Javascript to check if section is in the viewport and toggle `is-viewable` class dynamically. If section is in viewport then `is-viewable` class is applied. If section is not in viewport then `is-viewable` class is removed.

# Section Fields
These are the default section fields for both websites and [Landing Pages](Landing-Pages)


## Name
Name of the section. This field is not displayed anywhere to the website user but is used to create a class on the section html element. The name is converted to a slug and prepended with `is-`.

So a section with the name of `Purple Wedding` would produce a section element with a class `is-purple-wedding`. This allows you to apply CSS styles only to this specific section. **Always practice semantics!**

``` css

.is-purple-wedding{
    border-top: 1px solid purple;
}

```

### **PROTIP->** _This name should be semantic. From the [CMS Collection View](Flux-CMS-Basics#collection) you can only see this name and not the [title](#title)._

> **Note->** _A class based on the section id is also added to each section element. So a section with an id of `1234` would have the class `section-1234`._


## Active
Toggle button field that specifies whether the section is [active](#activating-pages) and is displayed on the website.

You can decide to make inactive sections display by adding a `t=1` url parameter to the url.

ex: `/about?t=1`

This is good for testing sections after the site is live.

## Type
- Dropdown field that specifies the [Section Type](Section-Type) of the section.
- If nothing is selected the [default](Section-Type#default) section type will be used.

Visit the [Section Type](Section-Type) page to view the different section types available and instructions on how to set them up.

> **Note->** _Many of the [Section Types](Section-Type) require the [Content field](#content) to specify which collection contains the extra section content._

### Type CSS
The type is also used to apply a CSS class to the section. The type is converted to a slug and prepended with `is-`.

So a section with a type of `image-series` would produce a section element with a class `is-image-series`. This allows you to apply CSS styles that will apply to all sections of this type.

``` css

.is-image-series .section-body{
    font-size: 1.5em;
}

```

> **Note->** _A class based on the section id is also added to each section element. So a section with an id of `1234` would have the class `section-1234`.

## Content
Dropdown field that specifies a collection that contains extra section content such as [Image Series](Section-type#image-series), [Photo Gallery](Section-type#photo-gallery), or a [Grid 4 Column](Section-type#grid-4-column).

### **PROTIP->** _When you are creating a section of a type that requires the content field, **create the content collection first** so you can specifiy the [Section Type](#type) and Content collection at the same time._

## Title
Title of the section.  This is a Mulitple Input String field so the title can be broken up into pieces to make it easier to apply different styles to different parts of the title.

You can change the number of title fields in the [Collection Edit View](Flux-CMS-Basics#collection-edit).

### Change number of title input fields    
1. Click the ![Gear Icon](http://flux.modiphy.com/resources/layout/default/images/icons/gear.png) and change the number of inputs to desired amount and click Save.
2. Click Save on the collection.

### Title Element and Classes
The title class is determined by whether the section has the `section` or `banner` class. The `section` and `banner` classes give the designer the ability to have different styles for each category of section.

Sections without `banner` class.
``` html
<h2 class="section-title">
    <span class="section-title-text section-title-text-1 is-block">
        Title Input Field 1
    </span>
    <span class="section-title-text section-title-text-2 is-block">
        Title Input Field 2
    </span>
</h2>
```

Sections with `banner` class.
``` html
<h2 class="banner-title">
    <span class="banner-title-text banner-title-text-1 is-block">
        Title Input Field 1
    </span>
    <span class="banner-title-text banner-title-text-2 is-block">
        Title Input Field 2
    </span>
</h2>
```

_Please view the [Section Type tables](Section-Type#section-type-tables) to see whether the `banner` class is used for specific sections._

_Please view the [Banner Section Type](Section-Type#banner) for a complete reference on sections with the `banner` class._

### Title CSS
The title color by default inherits color from the section element which is determined by the [background color](#bg-color).

Sections without `banner` class
``` css

.section-title {
  line-height: 1em;
  font-size: 2rem;
}

.is-primary .section-title, .is-secondary .section-title, .is-tertiary .section-title {
  color: inherit;
}

// only set margin if not last child
.section-title:not(:last-child) {
  margin-bottom: 0.25em;
}

@media screen and (min-width: 768px) {
  .section-title {
    font-size: 3rem;
  }
}

@media screen and (min-width: 1024px) {
  .section-title {
    font-size: 3.5rem;
  }
}

```

Sections with `banner` class
``` css

.banner-title {
  line-height: 1em;
  text-transform: uppercase;
}

.is-primary .banner-title, .is-secondary .banner-title, .is-tertiary .banner-title {
  color: inherit;
}

// only set margin if not last child
.banner-title:not(:last-child) {
  margin-bottom: 0.125em;
}

```

The `banner-title` class adds a smaller `margin-bottom` and sets `text-transform` to `uppercase`. The content of a section with the `banner` class is centered. 

_Please view the [Banner Section Type](Section-Type#banner) for a reference on sections with the `banner` class._

Notice if the [BG Color](#bg-color) field is set to any value other than `is-transparent` then the `section-title` **color property** will explicitly be set to `inherit`.

``` css

.is-primary .section-title, .is-secondary .section-title, .is-tertiary .section-title {
  color: inherit;
}

```

The [default BG Color CSS](#default-BG-Color-CSS) sets the **color property** of sections with a [BG Color](#bg-color) of 'is-primary', 'is-secondary', or 'is-tertiary' to **white**.


Title styles can be overwritten...
``` css

// for sections without 'banner' class
.section-title{
    color: red;
}

// set 'is-tertiary' sections title color instead of inheriting
// from section element
.is-tertiary .section-title{
  color: black;
}

.section-title-text-1{
    text-transform: uppercase;
}

.section-title-text-2{
    font-style: italic;
}

// for sections with 'banner' class
.banner-title{
    font-family: 'Georgia', serif;
}

.banner-title-text-1{
    font-weight: 700;
}

```

_Please view the [Section Type tables](Section-Type#section-type-tables) to see whether the `banner` class is used for specific sections._


## Body
Rich Text field that is displayed only if this field is not empty. Almost all the section types can utilize this field.

The [default](Section-Type#default) implementation is to display this beneath [title](#title).

### Section Body Element
Sections without `banner` class.
``` html

<div class="section-body content">
    {!! $section->body !!}
</div>

```

Sections with `banner` class.
``` html

<div class="banner-body content">
    {!! $section->body !!}
</div>

```

### Section Body Styles

Sections without `banner` class...
``` css

// removes some of the margin below the title only if
// section body is sibling
// https://www.w3schools.com/cssref/sel_element_pluss.asp
.section-title + .section-body {
  margin-top: -0.375em;
}

.section-body{
  font-size: 1rem;
}

// only set margin if not last child
.section-body:not(:last-child){
    margin-bottom: 1.25em;
}

@media screen and (min-width: 768px) {
  .section-body {
    font-size: 1.125rem;
  }
}

```

Sections with `banner` class...
``` css

// text is centered
.banner-body {
  max-width: 700px;
  margin: 0 auto;
  font-size: 1rem;
}

.banner-body:not(:last-child) {
  margin-bottom: 1em;
}

@media screen and (min-width: 768px) {
  .banner-body {
    font-size: 1.5rem;
  }
}

```

## Link Text
[Button](Button) Text. If this field or the [link url](#link-url) field is blank then no button is displayed.

## Link Url
Link url for optional [button](Button). If this field  or the [link text](#link-text) field is blank then no button is displayed. Almost all the section types can utilize this field.

All section buttons have a class of `section-button`. If the section has a class of `banner` then the button also has a class of `banner-button`.

The section button uses the default [button](Button) styles.  If the [BG Color](#bg-color) field is set to `is-primary` then the button background color will be changed to the `secondary` color and to the `tertiary` color on `:hover`.

``` css

// for sections without 'banner' class
.section-button{
    font-size: 2em;
}

// for sections with 'banner' class
// the element has both classes but you only need
// to use the "banner-button" selector
.banner-button .button-container{
    background-color: black;
}
```

View the [Button](Button) wiki page for a more detailed reference on how to apply styles to buttons.

## Link Target
Target for [button](Button) link.

## Image
Optional image that is displayed above the title in most [Section Types](Section-Type). [Section Type](#Secton-Type) reference will specify when the image is displayed differently.

### Image Element
``` html
<figure class="section-figure">
    <img class="section-image" src="{{ $section->image->imageUrl }} image" aria-hidden="true">
</figure>
```

> **Note->** _The *image* and *figure* element always have the same class no matter if section has `banner` class or not._

## BG Image
Optional background image for section.

### BG Image Implementation
The background image element is only added if an image is uploaded. If an image is found then a background image element and a [background image cover](#bg-image-cover) element are added.

Sections without `banner` class.
``` html

<div class="section-bg is-overlay is-bg-center is-bg-cover" style="background-image:url({{ $section->bgImage->imageUrl }});"></div>
<div class="section-image-cover is-overlay"></div>

```

Sections with `banner` class.
``` html

<div class="banner-bg is-overlay is-bg-center is-bg-cover" style="background-image:url({{ $section->bgImage->imageUrl }});"></div>
<div class="banner-image-cover is-overlay"></div>

```

_Please view the [Section Type tables](Section-Type#section-type-tables) to see whether the 'banner' class is used for specific sections._

#### BG Image Class
The CSS class of the [background image](#bg-image) element and the [background image cover](#bg-image-cover) element are determined by whether the section has a class `banner` or not.

| Class | BG Image Class | BG Image Cover Class
|:-------------:|:-------------:|:---:
| `section`     | `section-bg` | `section-bg-cover`
| `section banner` | `banner-bg`   | `banner-bg-cover`


_Please view the [Section Type tables](Section-Type#section-type-tables) to see whether the 'banner' class is used for specific sections._


#### BG Image Styles
The background image uses `is-bg-cover`, `is-bg-center`, `is-overlay` helper classes which apply the following styles.
``` css
// Resizes the background image to cover the entire container, even if it has
// to stretch the image or cut a little bit off one of the edges
// https://www.w3schools.com/cssref/css3_pr_background-size.asp
.is-bg-cover{    
    background-size: cover;
}

// https://www.w3schools.com/cssref/css3_pr_background-size.asp
.is-bg-center{    
    background-position: center center;
}

// Completely covers the first positioned parent
.is-overlay{
    bottom: 0;
    left: 0;
    position: absolute;
    right: 0;
    top: 0;
}

```

> **Note->** _These styles can be overwritten in the [Custom CSS](CSS-&-Fonts#custom-css)._

> **Note->** _The background image also has the `background-repeat: no-repeat` applied by default._

> **Note->** _These helper classes can be used on any element on the website._

#### BG Image Cover
If a [background image](#bg-image) is found then a background cover element is added. This can be used to apply a color overlay to the background image.

``` css

// for sections without 'banner' class
.section-bg-cover{
    background-color: rgba(0,0,0,0.85);
}

// for sections with 'banner' class
.banner-bg-cover{
    background-color: rgba(255,255,255,0.75);
}

```

_Please view the [Section Type tables](Section-Type#section-type-tables) to see whether the 'banner' class is used for specific sections._


## BG Color
Dropdown field that changes the background color of the section.

You have the following choices:

- `is-transparent`
- `is-primary`
- `is-secondary`
- `is-tertiary`

Your selection will apply the corresponding class to the section. Will default to `is-transparent`. Any option other than `is-transparent` will **change the font color to white**.

### Default BG Color CSS

``` css

.section.is-primary {
  background-color: #222;
}

.section.is-secondary {
  background-color: #444;
}

.section.is-tertiary {
  background-color: #aaa;
}

.section.is-primary, .section.is-secondary, .section.is-tertiary {
  color: #fff;
}

```


> **Note->** _If `is-transparent` is selected no styles are actually applied._

> **Note->** _On [Landing Pages] these are the defaults but for websites these colors will be determined by the design._

> **Note->** _Sections with `banner` class also have `section` class and will apply these same styles unless overwritten with another style._

### Updating BG Color CSS

The primary, secondary, and tertiary colors are determined by the design but can be overwritten...
``` css

.section.is-primary{
    background-color: red;
    color: yellow;
}

// for a section of a specific type

// if "is-primary" is selected on the "BG color" field.
// You need to include the "is-primary" class selector!
.is-photo-gallery.is-primary{
    color: pink;
}

// if "is-transparent" is selected on the "BG color" field.
// You don't need the "is-transparent" class selector
// because no background or color styles have been applied
.is-photo-gallery{
    color: blue;
}

```

_Please view the [Section Type tables](Section-Type#section-type-tables) to see whether the 'banner' class is used for specific sections._

> **Note->** _To change the `background-color` or `color` of a section with a class of `is-primary`, `is-secondary`, or `is-tertiary` you must select the section with the [BG Color](#bg-color) class and at least one other class. `is-transparent` does not apply any styles so you do not need to include the `is-transparent` class in the selector._

## Facebook Id
String Field that is used for the [Facebook Gallery](Section-Type#facebook-gallery), [Facebook Album](Section-Type#facebook-album), and [Facebook Feed](Section-Type#facebook-feed) section types.

## Youtube Id
Add a valid Youtube video id to this field to add a youtube video iframe player to [Default](Section-Type#default), [Banner](Section-Type#banner), [Video Left](Section-Type#video-left), and [Video Right](Section-Type#video-right) section types.

The responsive `youtube-container` class is applied maintaining a HD (16x9) ratio.

| Section Type | Youtube Player Implementation
|:-------------:|-------------:
| `default`     | Displayed between [body](#body) and [title](#title)
| `banner`      | Displayed between [body](#body) and [title](#title)
| `video-left`  | Displayed in column to left of section content column on screens tablet and larger (768px)
| `video-right` | Displayed in column to right of section content column on screens tablet and larger (768px)

## Responsive Helper
Dropdown field that adds the selected responsive helper class to the section to toggle visibility based on the screen size.

| Class | Mobile (up to 768px) | Tablet (Between 769px and 1023px) | Desktop (Between 1024px and 1191px) | Widescreen (1192px and above)
|:---:|:---:|:---:|:---:|:---:
| is-hidden-mobile | hidden | visible | visible | visible
| is-hidden-touch | hidden | hidden | visible | visible
| is-hidden-tablet | visible | hidden | hidden | hidden
| is-hidden-desktop | visible | visible | hidden | hidden
| is-hidden-widescreen | visible | visible | visible | hidden
| is-hidden-tablet-only | visible | hidden | visible | visible
| is-hidden-desktop-only | visible | visible | hidden | visible

### **PROTIP->**_These responsive helper classes can be added to any html element on the website._

## Extra Body
Rich Text field that is used on [Column Left](Section-Type#column-left) and [Column Right](Sections#column-right) section types.

Displayed above normal section content on mobile screen sizes. Displayed in a column to the left or right of the normal section content on tablet secreen sizes and above.
