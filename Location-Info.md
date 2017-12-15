[Basic collection](Basic-Collections) that contains the items for the location information displayed in the footer of each page. Each item uses the [type](#type) field to display information from the [Main Location](Locations#main-location).

There is an example of the default implementation for this [basic collection](Basic-Collections) at <http://starter.modiphy.com/default>. You can view the flux collection the example is using [here](http://flux.modiphy.com/site/manage/196#1858).

# On This Page
- Location Info Fields
- Location Info HTML
- Location Info CSS

# Location Info Fields

## Type
Dropdown field that selects information from the [Main Location](Locations#main-location) to be output to the `location-body` element. 

You have the following choices.
*See the [Location Info HTML](#location-info-html) and [Location Info CSS](#location-info-css) for a reference on the implementation of the Location Info items.*

- [Custom](#custom)
- [Address](#address)
- [Telephone](#telephone)
- [Toll Free](#toll-free)
- [Fax](#fax)
- [Hours](#hours)
- [Email](#email)
- [Social](#social)

### Custom
Will output the content from the [body](#body) field to the `location-body` element. This allows you to output whatever information is desired regardless of the [Main Location's](Locations#main-location) content.

*See the [Location Info HTML](#location-info-html) and [Location Info CSS](#location-info-css) for a reference on the implementation of the Location Info items.*

### Address
Outputs [Main Location's](Locations#main-location) [address](Locations#address). Clickable link to the [Main Location's](Locations#main-location) [google map link](Locations#google-map-url).

```html
<a href="{{ $mainLocation->googleMapUrl }}" target="_blank">
    <!-- Full Address -->
</a>
```

### Telephone
Outputs HTML link prepended with `tel:` to to the [Main Location's](Locations#main-location) [telephone number](Locations#telephone).

```html
<!-- Telephone link is changed to only use digits -->
<a href="tel:{{ $mainLocation->telephone->number }}">
    <!-- Telephone -->
</a>
```

### Toll Free
Outputs HTML link prepended with `tel:` to to the [Main Location's](Locations#main-location) [toll free number](Locations#toll-free).

```html
<!-- Telephone link is changed to only use digits -->
<a href="tel:{{ $mainLocation->tollFree->number }}">
    <!-- Toll Free -->
</a>
```

### Fax
Outputs [Main Location's](Locations#main-location) [Fax](Locations#fax) number.

### Hours
Outputs [Main Location's](Locations#main-location) [Hours](Locations#fax) multiline text field.

### Email
Outputs HTML link prepended with `mailto:` to to the [Main Location's](Locations#main-location) [email address](Locations#email).

```html
<a href="mailto:{{ $mainLocation->email }}">
    {{ $mainLocation->email }}
</a>
```

### Social
Uses the [Social Media](Social-Media) collection to output a nav. Does not rely on the [Main Location](Locations#main-location) content.

```html
<nav class="social-nav" itemscope itemtype="http://schema.org/Organization">
    <meta itemprop="name" content="Organization Name" />
    <link itemprop="url" href="http://starter.modiphy.com">

    <a class="social-nav-item" itemprop="sameAs" href="https://www.facebook.com/modiphy" target="_blank">
        <span class="icon is-medium">
            <i class="fa fa-facebook"></i>
        </span>                
    </a>

    <a class="social-nav-item" itemprop="sameAs" href="https://www.twitter.com/modiphy" target="_blank">
        <span class="icon is-medium">
            <i class="fa fa-twitter"></i>
        </span>                
    </a>

    ...

</nav>
```

## Title
Multiple Input String field used for the title of the location info item. 

*See the [Location Info HTML](#location-info-html) and [Location Info CSS](#location-info-css) for a reference on the implementation of the Location Info items.*

## Image
Optional image that appears above the [title](#title). Image should be saved 2x the desired dimensions.

*See the [Location Info HTML](#location-info-html) and [Location Info CSS](#location-info-css) for a reference on the implementation of the Location Info items.*

## Body
Only used if the [type](#type) field is set to `custom`. Outputs the HTML to the `location-info-body` element.

*See the [Location Info HTML](#location-info-html) and [Location Info CSS](#location-info-css) for a reference on the implementation of the Location Info items.*

# Location Info HTML

``` html

<div class="location-info footer-location-info"> 
    <div class="location-info-item">
        <!-- if image field is used  -->
        <div class="location-info-image is-hidden-touch">       
            <!-- Image width is set to half of what is uploaded-->
            <img src="{{ $item->image->url }}" aria-hidden="true" class="location-info-image" width="52">            
        </div>
        <!-- end if image field is used -->

        <div class="location-info-content">
            <h2 class="location-info-title">                    
                <span class="location-info-title-text location-info-title-text-1">
                    <!-- Title Field -->
                </span> 
            </h2>
        </div>
        <div class="location-info-body">
            <!-- HTML output depends on type field -->                 
        </div>
    </div>
    
    <!-- More Items -->

    <div class="location-info-item">
        ...
    </div>

    <div class="location-info-item">
        ...
    </div>

    ...

</div>

```

# Location Info CSS
``` css

/*
Location items are displayed vertically until tablet screen
sizes by default. Content is centered until table screen sizes as well.
https://www.w3schools.com/css/css3_flexbox.asp
 */
.location-info {  
  display: flex;  
  flex-direction: column;
  align-items: center;
}


/*
Starting at tablet screen sizes the items are displayed horizontally.
The "space-between" value is used to evenly distribute the items in the
available space.
https://www.w3schools.com/css/css3_flexbox.asp
 */
@media screen and (min-width: 768px) {
  .location-info {   
    flex-direction: row;    
    align-items: flex-start;    
    justify-content: space-between;
  }
}

.location-info-item {
  text-align: center;
}

/*
Items content is aligned to the left starting
when the items are displayed horizontally.
 */
@media screen and (min-width: 768px) {
  .location-info-item {
    text-align: left;
  }
}

@media screen and (max-width: 767px) {
  .location-info-item:not(:first-child) {
    margin-top: 1.125rem;
  }
}

/*
Default styles for the title and body elements
 */
.location-info-title {
  font-weight: 700;
  text-transform: uppercase;
  font-size: 1.25rem;
  margin-bottom: 0.25em;
  line-height: 1em;
}

.location-info-body {
  font-size: 1.125rem;
  line-height: 1.1em;
}

```
