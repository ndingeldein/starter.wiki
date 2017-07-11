A review of creating collections and loading defaults.

# Creating Collections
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
