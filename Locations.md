[Basic collection](Basic-Collections) that contains the items for each location related to the website.

There is an example of the default implementation for this [basic collection](Basic-Collections) at <http://starter.modiphy.com/default>. You can view the flux collection the example is using [here](http://flux.modiphy.com/site/manage/196#1738).

# On this Page
- [Main Location](#main-location)
- [Fields](#fields)
    + [Telephone](#telephone)
    + [Toll Free](#toll-free)
    + [Fax](#fax)
    + [Eamil](#email)
    + [Hours](#hours)
    + [Address](#address)
    + [Latitude](#Longitude)
    + [Longitude](#longitude)
    + [Google Place Id](#google-place-id)
    + [Google Map Url](#google-map-url)

# Main Location
The main location is the first location item in the locations collection.

# Fields

## [Telephone](#telephone)
`Masked String` field used for the telophone of the location.

**Note->** _By default the telephone number of the first item in the Locations collection will be displayed in the [Header](Header)._

> **Note->** _Select the ![Gear Icon](http://flux.modiphy.com/resources/layout/default/images/icons/gear.png) to create a pattern mask._

> a = alpha character (A-Z,a-z)
> 9 = numeric character (0-9)
> * = alphanumeric character (A-Z,a-z,0-9)
> ? = everything after is optional
> all other characters become part of the mask

An example would be if you want the number to appear as `225.123.4567` you would use the pattern `999.999.9999`

## [Toll Free](#toll-free)
`Masked String` field used for the toll free number of the location.

> **Note->** _View the [telephone](#telephone) field for instructions on using the `Masked String` field._


## [Fax](#fax)
Fax number of the location.

> **Note->** _View the [telephone](#telephone) field for instructions on using the `Masked String` field._

## Eamil
Email of the location

## Hours
Hours of the location. This is a `Text (multiline)` field and will recognize new lines added with ↩ Return.

## Address
Address of location.  Uses the `Address` field type which adds two street address, city, state, zip, and country fields.

## Latitude
Latitude of location used for placing [marker](https://developers.google.com/maps/documentation/javascript/markers) on a [Google Map](https://developers.google.com/maps/documentation/javascript/).

## Longitude
Longitude of location used for placing [marker](https://developers.google.com/maps/documentation/javascript/markers) on a [Google Map](https://developers.google.com/maps/documentation/javascript/).

### **PROTIP->** _An easy way to find the coordinates is to get them from the address bar in the browser when viewing the location in google maps. latitude is the first number and longitude is the second._

![Google Map Coordinates](https://flux.modiphy.com/api/196?img=coordinates)

## Google Place Id
This field is not usually required but can be useful in certain situations.

_From [Google Maps](https://developers.google.com/places/place-id)_
> Place IDs uniquely identify a place in the Google Places database and on Google Maps.

You can use the Google [Place ID Finder](https://developers.google.com/maps/documentation/javascript/examples/places-placeid-finder) to locate the id for the corresponding location.

## Google Map Url
Url for the location's [google map](https://www.google.com/maps) link. It is recommended to use the Directions Google Map link.
