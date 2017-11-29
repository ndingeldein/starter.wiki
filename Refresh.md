Sites using thes starter files locally cache API requests made to the Flux. Use `/refresh` to clear the cache to view the updates made to the CMS.

# On This Page
- [How to use refresh](#how-to-use-refresh)
    + [Refresh Everything](#refresh-everything)
    + [Refresh Pages](#refresh-pages)
    + [Refresh Basic Collections](#refresh-basic-collections)
    + [Refresh Specific Page Content](#refresh-specific-page-content)
- [Do not require refresh](#do-not-require-refresh)
    + [Rich Text Editor](#rich-text-editor)
    + [CSS](#css)
    + [Landing Pages](#landing-pages)
- [Require refresh](#require-refresh)

# How to use Refresh
To use `/refresh` simply visit the domain of the website with `/refresh` appended to the end.

- examples:
    + `http://starter.modiphy.com/refresh`
    + `http://starter.modiphy.com/refresh/pages`
    + `http://starter.modiphy.com/refresh/basic`
    + `http://starter.modiphy.com/refresh/home`
    + `http://starter.modiphy.com/refresh/path/to/page`

> **Note** _For better performance avoid using just `/refresh` and only refresh the specific collections that have been updated._

## [Refresh Everything](#refresh-everything)
To refresh all the collections use `/refresh`
### When to Use
When in doubt use `/refresh`. The goal would be to use this as infrequently as possible!

ex: `http://starter.modiphy.com/refresh`

## [Refresh Pages](#refresh-pages)
To refresh only the [pages](Pages) collections use `/refresh/pages`.
### When to Use
When you edit a page field, make a page active, or rearrange the order of pages.

ex: `http://starter.modiphy.com/refresh/pages`

> **Note** _You do not have to refresh if you have only edited a content in the [Rich Text Editor](Pages#rich-text-editor)._

## [Refresh Basic Collections](#refresh-basic-collections)
To refresh only the [basic collections](Basic-Collections) use `/refresh/basic`.
### When to Use
When you have edited any of the items or collections in the [basic collections](Basic-Collections).

> **Note** _You do not have to refresh if you have only edited a content in the [Rich Text Editor](Pages#rich-text-editor) of an item._

## [Refresh Specific Page Content](#refresh-specific-page-content)
To refresh the [content collection](Pages#content) of a specific [page](Pages) use `/refresh` plus the path to that page.

So if you wanted to refresh the blog content you would use `/refresh/blog`. You can even refresh child pages by using the full path to the content like `/refresh/parent-page/child-page`

> **Note** _You can refresh the home page sections by using `/refresh/home` even though the path to the home page doesn't have home._

### When to Use
When you have edited any of the items or collections in a [page content](Pages#content) collection such as a blog or events page.


# Do not require refresh
## Rich Text Editor
Any edits made to the rich text editor of an HTML Pages collection do not require `/refresh` because they are not cached locally.

> **Note** _Edits made to an HTML Field do require `./refresh`._

## CSS
Any edits made to the CSS do not require `/refresh` because they are not cached locally.

## Landing Pages
Landing Pages websites do not cache anything locally so there is no need to use `/refresh`!

# Require Refresh
Everything Else!
