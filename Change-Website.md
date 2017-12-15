[Admin](#Flux-CMS-Basics#admin) view where you can edit the website level properties.

# On This Page
- [Screenshot](#screenshot)
- [Fields](#fields)
    + [Name](#name)
    + [URL](#url)
    + [Google Analytics ID](#google-analytics-id)
    + [Facebook Pixel Code](#facebook-pixel-code)
    + [Default Meta Title](#default-meta-title)
    + [Editor CSS Urls](#editor-css-urls)
    + [Editor Typekit ID](#editor-typekit-id)
- [Collections](#collections)

# Screenshot
Screenshot of the Change Website view.

![Change Website View](https://flux.modiphy.com/api/196?img=change-website)

# Fields
The website fields can be found underneath the General Collection section on the [Change Website](Change-Website) view..

## Name
The name of the website. The name is used for the `og:site_name` meta property.

From [ogp.me](http://ogp.me/#optional)
> og:site_name - If your object is part of a larger web site, the name which should be displayed for the overall site. e.g., "IMDb".

## URL
The url of the website. This url is used for the url property for the [Organization Schema](http://schema.org/Organization)

## Google Analytics ID
The [Google Analytics](https://analytics.google.com) tracking id. 

### [Set up Analytics tracking](https://support.google.com/analytics/answer/1008080?hl=en)

## Facebook Pixel Code
[Facebook Pixel](https://www.facebook.com/business/a/facebook-pixel) Code used for conversion tracking, optimizing, and remarketing.

View the [Facebook Pixel Implementation Guide](https://www.facebook.com/business/help/952192354843755) to learn how to create a [Facebook Pixel](https://www.facebook.com/business/help/742478679120153?helpref=faq_content)


## Default Meta Title
- Specifies the Meta Title that will appear on every page that has a blank [Meta Title Field](Pages#meta-title).
- The Default Meta Title will be appended after the [page name](Pages#name) with a `-` as a separator.

> **Note->** _A page with a populated [Meta Title Field](Pages#meta-title) will only use what is explicilty in the Meta Title Field and will not append the [Default Meta Title]_(#default-meta-title).

## Editor CSS Urls
CSS urls can be added here and will be loaded and applied both by the Rich Text Editor and the actual website.

### Adding multiple CSS urls
You can add multiple urls by clicking the ![+](http://flux.modiphy.com/resources/layout/default/images/icons/add.png) icon below the **last** CSS url.

## Editor Typekit ID
Used to reference your [Typekit Fonts](https://typekit.com/fonts) which are loaded both by the Rich Text Editor and the actual website.

### Find Your Typekit ID
![Find Your Typekit ID](http://help.getbento.com/hc/en-us/article_attachments/210520508/Image_2016-08-12_at_7.15.41_PM.png)

# Collections
The collections section of the [Change Website](Change-Website) view. is used to do the following...
- rename collections
- rearrange the collections
- nest collections
- change the [accesibility](Flux-CMS-Basics#accesibility) of the collections with the `Show To` dropwdown
- select the [uploads](Uploads) collection that will be used by the Rich Text Editor to reference file uploads such as images, pdfs, and documents.
- delete collections with the ![X](http://flux.modiphy.com/resources/layout/default/images/icons/delete.png) icon.
- add new collections by clicking the ![+](http://flux.modiphy.com/resources/layout/default/images/icons/add.png) icon located on the right of the Collections heading.

> **Note->** _When adding collections from this view you will remain on the [Change Website](Change-Website) view. page and not have the ability to select a [type](Flux-CMS-Basics#type) or [load defaults](Flux-CMS-Basics#defaults).  It is recommended that you add collections from the_

