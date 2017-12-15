[Basic collection](Basic-Collections) that contains items for call to actions for website.

The Call to Actions collection is now a [Sections](Sections) collection with the [default section fields](Sections#section-fields). 

*Please view the [Sections](#sections) and the [Section Type](Section-Type) pages for reference.*

There is an example of the default implmementation at <http://starter.modiphy.com/default>. You can view the flux collection the example is using [here](http://flux.modiphy.com/site/manage/196#1739).

# On This Page

- [Call to Action Header Buttons](#call-to-action-header-buttons)
- [Call to Action Sections](#call-to-action-sections)
- [Call to Action Fields](#call-to-action-fields)

# Call to Action Header Buttons
Call to Actions header buttons are [buttons](Button) shown in the right side of the [header](Header). This is the default implmementation and may change based on the design.

**Note->** _[Landing Pages](Landing-Pages) do not have the Call to Action collection. Please view the [Landing Page Header Info](Landing-Pages#landing-page-header-info) for reference._

## Visibliity
Visibility of Call to Action header buttons varies depending on the screen size.

### On Mobile (less than 768px)
Only first button is shown to the left of the Menu Button.

### On Tablet (768px - 1191px)
All Call to Action buttons are shown to the left of the Menu Button.

### On Desktop (1192 and above)
All the Call to Action buttons are shown in the right side of the header above the Main and Secondary navigation.

# Call to Action Sections
The Call to Action sections are added to the bottom of the page above the [footer](Footer). Each Call to Action section will have the class `is-cta-section`.  The [section class](Sections#classes) for the index of the section is changed from `section-1`, `section-2`, etc to `section-cta-1`, `section-cta-2`, etc.

<!-- View the [Call To Action](Basic-Collections#call-to-action) section on the [Basic Collections](Basic-Collections) page for directions on creating the Call To Action collection. -->

# Call to Action Fields
Some of the [section fields](Sections#section-fields) for Call to Action items are used differently.

- [Link Text](#link-text)
- [Link Url](#link-url)

## Link Text
If this field is blank then the name field will be used for the header button text. Section button will not show if this field is empty.

## Link URL
If blank there will be no Call to Action header button for this item.

### Linking header button to section
You can have the header button link to the corresponding section by adding a `#` plus the [section slug class](Sections#section-classes) based on the section's name to this field. You would also leave the [Link Text](#link-text) field blank so the section button does not appear.

#### **_Linking to section Example_**
On <http://starter.modiphy.com/> the **CTA form** button links to the form section at the bottom of the page. You can view the item in the flux [here](http://flux.modiphy.com/site/item/196/1739#20529).

Notice the [Link Url](#link-url) field has the value `#cta-form` which matches the section slug based on the section's name. In this example `CTA Form` is converted to `cta-form`. The [Link Text](#link-text) field is left blank so the section button does not show.

**Note->** _Button in corresponding Call to Action section will only show if both [Link Url](#link-url) and [Link Text](#link-text) fields are not blank._
