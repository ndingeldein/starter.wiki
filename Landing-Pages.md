# On This Page

# Landing Page Fields

## Form Type
Dropdown field that determines the layout of the banner area and how the form is displayed.

There are 3 options

- [page-body-form](#page-body-form)
- [banner-form](#banner-form)
- [section-form](#section-form)

### page-body-form
Displays the [featured banner](#featured-banner) at the top of the page.
Displays the [form](#form) in a column to the right of the page content. The form is displayed below the page content on mobile screen sizes (less than 768px).

#### page-body-form HTML
A column with the `is-5` helper class is added. This creates a column using 5 out of the 12 grid columns. The page body content will fill the rest of the horizontal space.

*Please view the [bulma docs](https://bulma.io/documentation/columns/sizes/) for a reference on the grid CSS*

``` html

<div class="column is-5 form-column">
    <div class="page-body-form">
        <a class="anchor" name="form"></a>
        {!! app('page')->form !!}
    </div>
</div>

```

Notice the anchor tag that is used to link to the form.

#### page-body-form CSS
This is the CSS applied to the container of the form iframe.
``` css

.page-body-form {
  padding-bottom: 3rem;
}

@media screen and (min-width: 768px) {
  .page-body-form {
    margin: 3rem 0 0 10%;
    padding-left: 10%;
    border-left: 1px solid #ccc;
  }
}

```

#### Using with page-html section type
If you create a [page-html](Sections#page-html) section the form will be added similarly in a colum on the right.

### banner-form
Displays the [featured banner](#featured-banner) above the [form banner](#form-banner).

### section-form
Displays the [form section](#form-section) at the top of the layout instead of the [featured banner](#featured-banner).

## Form
HTML field for Iframe form code corresponding to this specific [Landing Page's](Landing-Pages) call to action.

> **Note:** _Since an HTML field is used you can add text with [ezedit styles](Fonts-&-CSS#ezedit-css) above the form._

## Form Image
Optional background image for the [banner form](#form-banner) used on with the [banner-form](#banner-form) [Form Type](#form-type). 

*Uses same implementation as the [BG Image](Sections#bg-image) section field.*

## Banner Title
Banner Title text. Applied to [featured banner](#featured-banner) using `banner-title` implementation or [form section](#form-section) using the `section-title` implementation.

*Please view the [section title](Sections#title) reference to learn about section titles and banner titles*

> **Note:** _Will use page [title](Pages#title) field if blank._

## Banner Body
HTML field used for 'banner-body' of [featured banner](#featured-banner) or `section-body` of [form section](#form-section)

> **Note:** _Will only be displayed if field is not blank._

## Banner Image
Optional background image for [featured banner](#featured-banner) and [form section](#form-section). 

*Implementation is the [BG Image](Sections#bg-image) section field with the `banner` class.*

## Call to Action Type
Dropdown field that defines which type of section to use for the [Call to Action section](#call-to-action-section). There are two choices.

- [banner](#call-to-action-banner-type)
- [section](#call-to-action-section-type)

Both will add a section with a `is-cta` class to the bottom of the layout above the [footer](Footer). The [banner](#call-to-action-banner-type) will add a `is-cta-banner` class to the **section** element. The [section](#call-to-action-section-type) will add a `is-cta-section` class to the **section** element

### Call To Action Banner Type
The `banner` type will add a [banner section](Section-Type#banner) using the [title](#call-to-action-title), [body](#call-to-action-body), [image](#call-to-action-image), and [bg color](#call-to-action-bg-color) fields.

The section will have the normal banner classes along with adding `is-cta` and `is-cta-banner` classes. 

``` html

<section class="section banner is-cta is-cta-banner is-transparent">
<!-- Normal banner implementation -->
</section>
```

> **Note:** _Both [banner](#call-to-action-banner-type) and [section](#call-to-action-section-type) sections will have a `is-cta` class._

> **Note:** _The [bg color](#call-to-action-bg-color) will default to `is-transparent`. Check out the [section bg color](Sections#bg-color) for more general application of section background colors._


### Call To Action Section Type
The `section` type will add a [default section](Section-Types#default) using the [title](#call-to-action-title), [body](#call-to-action-body), [image](#call-to-action-image), and [bg color](#call-to-action-bg-color) fields.

The section will have add `is-cta` and `is-cta-section` classes.

``` html

<section class="section is-cta is-cta-section is-transparent">
<!-- default section implementation -->
</section>
```

> **Note:** _Both [banner](#call-to-action-banner-type) and [section](#call-to-action-section-type) sections will have a `is-cta` class._

> **Note:** _The [bg color](#call-to-action-bg-color) will default to `is-transparent`. Check out the [section bg color](Sections#bg-color) for more general application of section background colors._

## Call To Action Title
Multiple Input String field used for [Call to Action section](#call-to-action-section) title. Will use same implementation as a [section title](Sections#title).

_Check out the [section title css](Sections#title-css) and the [banner section type css](Section-Type#banner-css) to see the differences between the title implemenation of [sections](Sections) with and without the [banner](Section-Type#table class)._

You can select the title using the `is-cta` section class
``` css

// if banner cta type

// select with 'is-cta' class on the section
.is-cta .banner-title{
    font-family: 'Georgia', serif;
}

.is-cta .banner-title-text-1{
    font-weight: 700;
}


// if section cta type

// select with 'is-cta' class on the section
.is-cta .section-title{
    font-family: monospace;
}

.is-cta .section-title-text-2{
    text-transform: uppercase;
}

```

*Check out [section title css](#title-css) for a reference on how to apply title colors*

## Call To Action Body
Optional HTML field for [Call to Action section](#call-to-action-section). Will be added to either the `banner-body` or `section-body` depending on what [Call to Action Type](#call-to-action-type) is selected.

*Uses same implementation as the [section body field](Sections#body)*

## Call to Action Image
Optional background image for the [Call to Action section](#call-to-action-section).

*Uses the [BG Image section field](Sections#bg-image) implementation.*

## Call To Action BG Color
Dropdown field used to set the background color class of the [Call to Action section](#call-to-action-section).

*Uses the [BG Color section field](Sections#bg-color) implementation.*

> **Note:** _Will default to `is-transparent`.**

## Telephone
Telephone number for this specific [Landing Page's](Landing-Pages). Displayed in top right of header on tablet screen sizes and greater (768px and up).

On mobile (less than 768px) screen sizes a 'Call' [button](Button) will be displayed with the `is-small` helper class.

``` html
<a class="mobile-header-button is-small button" href="tel:2255551234" target="_self">
    <span class="button-container">
        <span class="button-text">Call</span>
    </span>
</a>
```


> **Note:** _Will only be displayed if field is not blank._

## Telephone Title
Optional title that is displayed above [telephone](#telephone) number in header.

### Telephone Title CSS
``` css

.header .telephone {
  text-align: right;
}

.telephone-title {
  line-height: 1em;
}

.telephone-title-text {
  display: block;
  white-space: nowrap;
}

```

> **Note:** _Will only be displayed if field is not blank._

## Remarketing Code
Multiline Text field for Google Remarketing Tag Code for this specific [Landing Page's](Landing-Pages).

## Facebook Pixel Code
Multiline Text field for Facebook Pixel Code for this specific [Landing Page's](Landing-Pages).

## Form Title
Deprecated and no longer in use.

## Form Description
Deprecated and no longer in use.

# Landing Page Section Fields

## Navitem
Hero Toggle field used to add a nav to the header.

### Navitem HTML
``` html
<nav class="section-nav  is-hidden-touch" itemscope="" itemtype="http://schema.org/SiteNavigationElement">
    <ul class="section-nav-list">  
        <li class="section-nav-item">
            <a itemprop="url" class="section-nav-link" href="#section-name">
                <span itemprop="name" class="section-nav-text">
                    Section Name
                </span>
            </a>
        </li>
        <!-- ... -->
    </ul>
</nav>
```

Notice it is uses the `is-hidden-touch` helper class which hides the element on touch devices (screens less than 1024px).

### Navigation CSS
``` css

.section-nav-list {    
    display: flex;
}

.section-nav-item {    
    margin-left: 1em;
}

```

You can add your own styles to nav links in the [custom css](Fonts-&-CSS#custom-css).
``` css
.section-nav-link{
  color: white;
  text-transform: uppercase;
}

.section-nav-link:hover{
  color: blue;
}

.section-nav-link:active{
  color: yellow;
}
```

# Featured Banner

# Form Banner

# Form Section
