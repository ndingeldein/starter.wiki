[Basic collection](Basic-Collections) that contains main call to action for the website. Usually there is only one call to action but you can add multiple items to the collection to display more items.

View the [Call To Action](Basic-Collections#call-to-action) section on the [Basic Collections](Basic-Collections) page for directions on creating the Call To Action collection.

# On this Page
- [Fields](#fields)
    + [Title](#title)
    + [Description](#description)
    + [Link][#link]
        * [Link Text][#link-text]
        * [Link URL][#link-url]
        * [Link Target][#link-target]
    + [Image][#image]
    + [Form][#form]
- [Implementation](#implementation)
    + [Featured Banner](#featured-banner)
        * [Icon Banner](#icon-banner)
        * [Form Column](#form-column)
    + [Header Button](#header-button)
    + [Mobile Nav Button](#mobile-nav-button)

# Fields
These are the default fields used for the Call To Action collection items. These may change from site to site based on the design and content for the main call to action.

## Title
Title text for the Call To Action [Featured Banner](#featured-banner).  

> **Note** _This can be either a `String (single Line)` field or a `String (multiple inputs)` field._

## Description
Description text for the Call To Action [Featured Banner](#featured-banner).

## Link
Link fields for the Call To Action button which appears in all [implementations](#implementations) of the Call To Action.

### Link Text
Button text.

### Link URL
Button link.

### Link Target
Button link [target](https://www.w3schools.com/tags/att_a_target.asp).

## Image
Optional image that will appear as background image on [Featured Banner](#featured-banner). By default this image will be aligned to the right grid line of the Content Container and be centered vertically.

## Form
Optional form field that can be used for an html form.

> **Note** _If this field has any content then the [Form Column](#form-column) implementation will be used in the [Featured Banenr](#featured-banner)._

# Implementation

## Featured Banner
The featured banner is the section of the page layout that appears below the page content and above the footer. The default implementation is the [Icon Banner](#icon-banenr).  If there is any content in the [form](#form) field then the [Form Column](#form-column) implementation will be used.

#### Text Content
The content consists of a [title](#title), [description](#description), and button. The text content will be centered on mobile devices and left aligned to the Content Container grid line on devices 768px wide and above.

### Icon Banner
Default implementation of the [Featured Banner](featured-banenr). 

Displays the [Image](#image) field as background image aligned to the right grid line of the Content Container and be centered vertically.

### Form Column
[Featured Banner](#featured-banner) implementation that displays the Featured Banner content in a two column grid.  The text content will appear in the left column and the form content in the right column.

The columns will display side by side until 1024px wide screens. On screens smaller than 1024px the text content will appear above the form.

## Header Button
The Call To Action button will appear in the [Header](Header), replacing the logo on scroll. 

> **Note** _You can override this functionality on widescreen devices (1192px) and larger by checking  [Show Scroll Logo](#show-scroll-logo) field in the [Website Settings](Website-Settings) collection._

## Mobile Nav Button
The Call To Action button will appear in the bottom of the content of the [Mobile Nav](Header#mobile-nav) flyout menu.
