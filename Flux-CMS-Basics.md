# On This Page
A review of creating collections and loading defaults.

- [Views](#views)
    + [Admin](#admin)
        * [Website](#website)
        * [Change Website](#change-website)
        * [Collection Edit](#collection-edit)
    + [CMS](#cms)
        * [Collection](#collection)
        * [Item](#item)
- [Creating Collections](#creating-collections)
    + [Name](#name)
    + [Accessibility](#accessibility)
    + [Type](#type)
    + [Defaults](#defaults)

# Views
Websites in the Flux are are managed in two different parts, the [Admin](#admin) views and the [CMS](#cms) views. 

The differences between the two types of views can be summarized as...

- Admin views are where you manage collections
- CMS views are where you manage the items in the collections.

There is more to the admin views than just managing collections but these axioms hold true most of the time.

## Admin
The admin views are where you can edit the website properties and manage the collections and their fields.

### Website
The main website admin view. Currently this view does not have much functionality but instead displays the main website properties and all the collections.

This view is separated into the [General Information](#general-information-section) and [Collections](#collections-section) sections.

> **Note->** _This is the preferred view to [create collections](#create-collections) from_

![Main Website View](https://flux.modiphy.com/api/196?img=website)

#### General Information Section
- You can click on the ![CMS Icon](http://flux.modiphy.com/resources/layout/default/images/icons/cms.png) icon to get to the [CMS](#cms)
- You can click on the ![Edit Icon](http://flux.modiphy.com/resources/layout/default/images/icons/edit.png) icon to edit the website in the [Change Website](Change-Website) view.


#### Collections Section
In this section each collection is listed with relevant information in each collumn.

On the right side of each collection row there are three icons.
- You can click on the ![CMS Icon](http://flux.modiphy.com/resources/layout/default/images/icons/cms.png) icon to get to the CMS[#cms]
- You can click on the ![Edit Icon](http://flux.modiphy.com/resources/layout/default/images/icons/edit.png) icon to edit the website in the [Change Website](Change-Website) view.
- - You can click on the ![Delete Icon](http://flux.modiphy.com/resources/layout/default/images/icons/delete.png) icon to delete a collection.


### Change Website
The [Change Website](Change-Website) view is where you can edit the website level fields such as the [url](Change-Website#url) or [Google Analytics Id](Change-Website#google-analytics-id) along with adding [css and font urls](Change-Website#editor-css-urls) to the the Rich Text Editor and the actual website.

For a more detailed reference of this view visit the [Change Website](Change-Website) wiki page.

![Change Website View](https://flux.modiphy.com/api/196?img=change-website)

### Collection Edit
The collection edit view is the same view that you use to [creat collections](#create-collections). Here you can edit the collection [name](#name), [accessiblity](#accessibility),[ type](#type), fields, and load [defaults](#defaults)

![Collection Edit View](https://flux.modiphy.com/api/196?img=collection-edit)

## CMS
The CMS is where all users have access to create and manage the items within the website collections.

The two CMS views are the [collections](collections) view and the [item](#item) view.

### Collection
Select the collection you want to add or manage items using the collection dropdown.

![Collection Dropdown](https://flux.modiphy.com/api/196?img=cms)

> **Note->** _Each collection will display differently according to its [collection type](#type)._

### Item

# Creating Collections
The preferred method for creating collections is by clicking the ![+](http://flux.modiphy.com/resources/layout/default/images/icons/add.png) icon on the [main website](#website) view.

There are four main parts when creating collections for a website.
- [Name](#name)
- [Accessibility](#accessibility)
- [Type](#type)
- [Defaults](#defaults)

## Name
A few things to note about collection names.
- They are not case sensitive and the underlying code will convert them to a url safe slug. For example **Banner Images**, **banner images**, and **banner-images** will all be evaluated equally.

- Sometimes the name of the collection matters sometimes it won't. Whether the name matters in a specific situation will be specified.

## Accessibility
Accessibility determines what type of user is able to view the collection. When creating the collection you can specify the option with the **Show To:** dropdown.

![Show To Dropdown](https://flux.modiphy.com/api/196?img=show-to)

There are two options
- Basic -> will show the collection to all users
- Administrator -> will show the collection to Admin and Affiliate users.

## Type
Collection Type determines the file type for the items of a collection. You have the following choices.
- Images - Allows uploading of jpg, png, etc
- HTML Pages - Allows uploading, creating, and editing of HTML files using Rich Text Editor
- CSS File - Allows uploading, creating, and editing of CSS files using CSS editor
- PDFs - Allows uploading of PDFs
- Files - Allows uploading of a multitude of various web safe file types.
- Generic Items - Specifies no file type to be associated with these items.
- No Items - Specifies that the collection will have no items. This is used when you want to create a collection simply to contain other collections.

Each collection type also has properties that are made available once you select a type that are only available from the [collection edit](#collection-edit) view and will change depending on what type you select.

> **Note->** _Only the HTML Pages and Generic Items collection types allow the nesting of items._

![Collection Type Dropdown](https://flux.modiphy.com/api/196?img=collection-type)


## Defaults
*Creating defaults and explanations of the various field types will not be covered here. Explanations and instructions for field types will be provided when needed.*

Load in defaults by clicking the down arrow button on the right of the `fields` taskbar.
![Defaults](https://flux.modiphy.com/api/196?img=defaults)

Defaults allow you to load in a predefined set of fields when creating a collection. Defaults are an extension of the collection type. The collection type allows you to specify what type of files the collection will contain while the default lets you specify the fields/properties that the items will have.

A few things to note about defaults.

- You can load in more than one default at a time
- You can still add and delete fields after loading in default fields.
- They are collection specific. So any edits you make to the fields after loading them in will only affect the current collection you are editing.
