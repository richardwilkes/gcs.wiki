Containers are elements that store other elements, for organizational or functional purposes, like pages in a book. They can be added directly to the [[Character Sheet]], or included through a [[Character Template]].

# Usage
In the character sheet, containers pretty much just sit there. Holding stuff. As part of a template, a container can perform actions when the template is applied. The container context menus may have options to create, edit, duplicate, delete, and [[toggle the state|Toggle State]]. These actions affect the container and all contents.

Containers can be nested to a depth greater than your patience to try and set them up. Nesting template containers with Template Choices configured is most likely not going to work out as expected. This is because, until a selection is made, the sub-container has zero points or count. This will defeat the template's depth first operation process. So, just don't.

Containers are displayed in the Character Sheet as a named sub-grouping of elements.

**Fancy Tip:** To setup a reusable container, set up the container in a library, with all the elements as needed (e.g: an equipment inventory). The container can then be added to any number of templates or characters sheets, as [[unlinked data]].

# Fields
Between all the various containers, some of these fields are not available and some appear after the container is first saved.

## Common
[[Notes]], [[Tags]], [[Page Reference]]

## Name
The required container name, as displayed in the parent field.

## Template Choices
This field set is used to set the operation when the [[Template]] is applied. This operation only occurs if the container is part of a template.

The first field is the requirement type:
* Not Applicable: no operation is done (default)
* Count: the number of elements
* Points: the point value of the elements

Second field is the operator:
* is anything: any value (default)
* is: must equal this amount
* is not: can not equal this amount
* is at least: minimum amount
* is at most: maximum amount

Third field is a numeric value for the count or points. Blank by default.

Using Count or Points, the settings are displayed as part of the template container title information.

The three defaults means the template container and all its contents are duplicated to the character sheet. Selecting Count or Points will duplicate the selections to the character sheet *without* the container.

## Enabled
See [[Toggle State]]

# Parent
Container, [[Equipment]], [[Skill]], [[Trait]]

# Related
