# On This page
- [CSS](#css)
    - [Typical Set Up](#typical-set-up)
    - [Ezedit CSS](#ezedit-css)
    - [Custom CSS](#custom-css)
    - [Wufoo CSS](#wufoo-css)
    - [Adding Additional CSS](#adding-additional-css)
- [Fonts](#fonts)
    - [Google Fonts](#google-fonts)
    - [Typekit Fonts](#typekit-fonts)
- [Adding CSS URL](#adding-css-url)
    

# CSS
## Typical Set Up
The typical set up for a website will have three css files.
- custom
- ezedit
- wufoo

![Typical CSS Set Up](http://flux.modiphy.com/api/196?img=css-typical)

## Ezedit CSS
The ezedit.css file should contain all the styles you want to be accessible in the Rich Text Editor. These styles will also be applied to the actual website.

There are two steps to add the ezedit CSS file.
1. Add or upload the **ezedit** CSS file into the CSS collection
2. [Add the CSS url](#adding-css-url) to the `Editor CSS Urls:` field in the [Change Website](Change-Website) view.

**Example URL:** `https://flux.modiphy.com/api/161?css=ezedit`

> **Note->** _The only thing that needs to change in the url from site to site is the Site ID._


> **Note->** _The name of the ezedit file does not actually matter but remember when adding it to the `Editor CSS Urls:` field in the [Change Website](Change-Website) view. the name in the url needs to match._

![Ezedit Styles Select](http://flux.modiphy.com/api/196?img=ezedit-styles)

## Custom CSS
By default the website will look for a CSS file in the CSS collection with the name of **custom**. To take advantage of this, simply add or upload a CSS file with the name of **custom** and begin adding your own styles.

> **Note->** _You do not need to add this css url to the `Editor CSS Urls:` field in the [Change Website](Change-Website) view. because it is automatically loaded in by the website and it **should not be loaded into the Rich Text Editor**_

## Wufoo CSS
There are three steps to add a wufoo CSS file.
1. Add or upload the **wufoo** CSS file into the CSS collection
2. [Add the CSS url](#adding-css-url) to the `Editor CSS Urls:` field in the [Change Website](Change-Website) view.
3. Add url to the Wufoo form


**Example URL:** `https://flux.modiphy.com/api/161?css=wufoo`

> from [How to Use Custom CSS to Further Customize the Look of your Wufoo Forms
](https://www.wufoo.com/guides/use-form-anatomy-custom-css/)

![Adding Wufoo CSS Url](http://farm6.static.flickr.com/5124/5373596482_068be100e9_o.png)


> **Note->** _The only thing that needs to change in the url from site to site is the Site ID._

> **Note->** _Also you can add as many wufoo CSS files as you want by simply adding or uploading another file with a different name and folowing the same steps above._

## Adding additional CSS
There are two steps to adding CSS to the website.  

1. Create the CSS file either by adding an item to the CSS collection or by using a CSS url somewhere else on the internet.
2. [Add the CSS url](#adding-css-url) to the `Editor CSS Urls:` field in the [Change Website](Change-Website) view..

> **Note->** _This is also how you add fonts that use css urls to the website. Most common example of this is a Google Font. This is explained in the [Fonts](#fonts) section on this page._

# Fonts

### A few things to consider about Fonts
- Fonts are loaded and applied both to the Rich Text Editor and the actual website.
- There are two types of fonts that can be added.
    - [Google Fonts](#google-fonts)
    - [Typekit Fonts](#typekit-fonts)
- Both types can be used on the same site.

## Google Fonts
[Google Fonts](https://fonts.google.com/) are added similarly to CSS files because Google Fonts use CSS urls.

There are two steps to add a Google Font.
1. Get the CSS url from [Google Fonts](https://fonts.google.com/)
2. [Add the CSS url](#adding-css-url) to the `Editor CSS Urls:` field in the [Change Website](Change-Website) view.

> **Note->** _When adding a Google Font url to the `Editor CSS Urls:` field make sure to separate different fonts into different urls_

![Multiple Fonts](http://flux.modiphy.com/api/196?img=fonts-multiple)

## Typekit Fonts
[Typekit Fonts](https://typekit.com/fonts) are added to the website in two steps.
1. Get the Tyepkit ID for your font kit.
2. Add the Typekit ID to the 'Editor Typekit ID:' field in the [Change Website](Change-Website) view.

![Multiple Fonts](http://flux.modiphy.com/api/196?img=typekit)


# Adding CSS Url
Add CSS urls by adding the url to the [Editor CSS Urls](Change-Website#editor-css-urls) field in the [Change Website](Change-Website) view..

![Ezedit Styles Select](http://flux.modiphy.com/api/196?img=editor-css-urls)


> **Note->** _You can add multiple urls by clicking the ![+](http://flux.modiphy.com/resources/layout/default/images/icons/add.png) icon below the **last** CSS url._

> **Note->** _CSS urls will be applied and loaded to the Rich Text Editor and the actual website._

