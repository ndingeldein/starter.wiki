The Basic Collections are the default collections that the website code is looking for to create the website layout and populate the pages with content.

# Creating Basic Collections
This section will provide the instructions for creating the basic collections.  For each collection there is a type, default, and accessibility listed along with extra instructions to be followed when creating the collection.  Some basic collection items also contain a wiki link to a more detailed explanation of how to add and edit items in that specific collection or links to relevant wiki pages.

> **Note:** _The names for these collections do matter._

- [Settings](#settings)
- [Pages](#pages) - Holds the items
    - [Nav](#nav) - Main Navigation
    - [Secondary Nav](#secondary-nav) - secondary navigation
    - [Extra Pages](#extra-pages) - contains pages that should not appear in the navigation
- [Assets](#assets) - images such as the logo, watermark, etc
- [CSS](#css) - contains the custom, ezedit, and wufoo css
- [Uploads](#uploads) - allows Basic Users to upload content to be used in the Rich Text Editor
- [Locations](#locations) - local business information
- [Call To Action](#call-to-action) - main call to action content
- [Social Nav](#social-nav) - Facebook, Twitter, etc
- [Banner Images](#banner-images) - images that appear at top of pages
- [Client Image Uploads](#client-image-uploads)
- [Home Page Content](#home-page-content) - home page section content and parent collection

## Settings
- **Type:** Generic
- **Default:** Website Settings
- **Accessibilty:** Admin

### Additional Instructions
- Add an item to this collection.


## Pages
- **Type:** No Items
- **Default:** None
- **Accessibilty:** Basic

### Additional Instructions
- After creating the other pages collections nest them under this collection.

## Nav
- **Type:** HTML Pages
- **Default:** Page
- **Accessibilty:** Basic

### Additional Instructions
- Check `Yes` for Nesting
- Set the `Max Depth` to 2.  

> **Note:** _These options will only show after selecting `Generic Items` from the `Type` dropdown_.

![Nesting](https://flux.modiphy.com/api/196?img=nesting)

### Additional Instructions
- Select the Hero radio button for the `Active` field.

![Hero](https://flux.modiphy.com/api/196?img=hero)

Click on the options (Gear Icon) for the `Content` field and then click save.

![Hero](https://flux.modiphy.com/api/196?img=section-content)


## Secondary Nav
- **Type:** HTML Pages
- **Default:** Page
- **Accessibilty:** Basic

### Additional Instructions
- Select the Hero radio button for the `Active` field.

> **Note:** _Secondary Nav, Extra Pages, and any other pages collection you create underneath the Pages collection should use the same setup._

## Extra Pages
- **Type:** HTML Pages
- **Default:** Page
- **Accessibilty:** Basic

### Additional Instructions
- Select the Hero radio button for the `Active` field.

> **Note:** _The name of the Extra Pages collection does not matter._

> **Note:** _Extra Pages and any other pages collection you create underneath the Pages collection should use the same setup. You can add as many collections as you want. All the items will create pages available to visit_


## Assets
- **Type:** Images
- **Default:** None
- **Accessibilty:** Admin

You can visit the [Assets](Assets) page to find a detailed list of all the assets the website will attempt to load in and use.

## CSS
- **Type:** CSS File
- **Default:** None
- **Accessibilty:** Admin

You can visit the [CSS-&-Fonts](CSS) page to learn more about adding styles to the Rich Text Editor and how to add your own custom styles.

### Additional Instructions
- Add ezedit css url from the website edit view using the website id number

`https://flux.modiphy.com/api/184?css=ezedit`

![Hero](https://flux.modiphy.com/api/196?img=ezedit-url)

## Uploads
- **Type:** File
- **Default:** None
- **Accessibilty:** Basic

### Additional Instructions
- Set as uploads collection from the website edit view using the radio button in the `Upload` column 

![Hero](https://flux.modiphy.com/api/196?img=uploads)

## Locations
- **Type:** Generic
- **Default:** Locations
- **Accessibilty:** Admin

## Call To Action
- **Type:** Generic
- **Default:** Call To Action
- **Accessibilty:** Admin

## Social Nav
- **Type:** Generic
- **Default:** Social Nav
- **Accessibilty:** Basic

## Banner Images
- **Type:** Images
- **Default:** None
- **Accessibilty:** Admin

## Client Image Uploads
- **Type:** Images
- **Default:** None
- **Accessibilty:** Basic

## Home Page Content
- **Type:** Generic Items
- **Default:** Section
- **Accessibilty:** Basic

### Additional Instructions
- Click on the options (Gear Icon) for the `Content` field
- And then click save.

![Hero](https://flux.modiphy.com/api/196?img=section-content)

> **Note:** _Make sure to click save both on when setting the options on the `Content` field and on the entire collection so the changes will take effect_
