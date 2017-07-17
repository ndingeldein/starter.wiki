[Basic collection](Basic-Collections) that contains social nav for the website.

View the [Social Nav](Basic-Collections#social-nav) section on the [Basic Collections](Basic-Collections) page for directions on creating the Social Nav collection.

# On this Page
- [Fields](#fields)
    + [Platform](#platform)
    + [Link][#link]
        * [Link Text][#link-text]   
        * [Link URL][#link-url]
        * [Link Target][#link-target]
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

> **Note** _You can add any [Font Awesome Icon](http://fontawesome.io/icons/) to the the platform field in the [Collection Edit](Flux-CMS-Basics#collection-edit) view of the [Social Nav](Social-Nav) collection. **Make sure you do not include the "fa-"** from the icon class._

## Link

### Link Text
Does not do anything.

### Link URL
Social link url.

### Link Target
Social link [target](https://www.w3schools.com/tags/att_a_target.asp).

# Implmentation
The default implementation of the social nav is to be displayed in the bottom left of the last [footer](Footer) section.

> **Note** _The Social Nav can be displayed in other areas depending on the design of the website._

> **Note** _Everywhere the Social Nav is displayed the [sameAs](http://schema.org/sameAs) is applied to the [Organization](http://schema.org/Organization) account associated with the website._
