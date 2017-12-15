[Basic collection](Basic-Collections) that contains Social Media for the website.

There is an example of the default implementation for this [basic collection](Basic-Collections) at <http://starter.modiphy.com/default>. You can view the flux collection the example is using [here](http://flux.modiphy.com/site/manage/196#1740).

# On this Page
- [Fields](#fields)
    + [Platform](#platform)
    + [Link](#link]
        * [Link Text](#link-text)   
        * [Link URL](#link-url) 
        * [Link Target](#link-target)
- [Implementation](#implementation)

# Fields
## Platform
Dropdown field consisting of the following social media platforms...
- facebook
- twitter
- google-plus
- linkedin
- youtube
- instagram
- pinterest
- reddit

> **Note->** _You can add any [Font Awesome Icon](http://fontawesome.io/icons/) to the the platform field in the [Collection Edit](Flux-CMS-Basics#collection-edit) view of the [Social Media](Social-Media) collection. **Make sure you do not include the "fa-"** from the icon class._

## Link

### Link Text
Does not do anything.

### Link URL
Social link url.

### Link Target
Social link [target](https://www.w3schools.com/tags/att_a_target.asp).

# Implmentation
The default implementation of the Social Media is to be displayed in the bottom left of the last [footer](Footer) section.

> **Note->** _The Social Media can be displayed in other areas depending on the design of the website._

> **Note->** _Everywhere the Social Media is displayed the [sameAs](http://schema.org/sameAs) is applied to the [Organization](http://schema.org/Organization) account associated with the website._
