Templates are collections of elements from all the possible types. They consist of [[Traits]], [[Skills]], [[Spells]] [[Equipment]] and even [[Notes]]. Pretty much everything you can add to a character can be a template first. Templates represent races, skill classes, gear sets, etc. Pretty much anything a character might have in common with others, can be a template.

A template is applied to a character, which may include selection options. Once complete, all various elements are added to the [[Character Sheet]]. After being applied, templates are [[no longer connected|unlinked data]] to the character sheet.

**Fancy Tip:** Add a Note with the text "<template_name> vX.X". If the template is modified, update the version number. When the template is applied, the note is copied to the character sheet and shows which version of the template was used for that character.

# Usage
## New
```File -> New Character Template```

What looks like the lower half of the character sheet will appear. Empty.

## Modify
As with all windowing systems, there is more ways to do just about everything, but this will get things going.

* Add:
  * Select the template to add elements of any type from the menu bar
  * ```Item -> New <element>```
  * Add an element from the blocks context menu
  * Drag and drop from a library
* Edit:
  * Select the element and ```Edit -> Open Detail Editor```
  * Double click element
  * ```<element context menu> -> Open Detail Editor```
* Duplicate:
  * Select the element and ```Edit -> Duplicate```
  * ```<element context menu> -> Duplicate```
* Delete:
  * Select the element and ```Edit -> Delete```
  * ```<element context menu> -> Delete```

When adding elements, some present pop-up dialogs to get user input for option and modification input (e.g: a skill with a specialization requirement). When adding these types of elements to a template, the dialogs are not presented and the element is added to the template as is. The assumption is that the dialogs will be resolved when the template is applied. If that is desired, then leave them be.

To pre-select options, edit the element and make the changes. Do this if all the options are the same for the target characters (e.g.: a racial language, types of natural attacks, hatred of bagels).

Anything with modifiers still presents the dialogs, but can have them pre-selected in the template.

Containers are where all the advanced functionality and fancy footwork is done for templates. See [[Containers]] for details.

**Fancy Tip:** Place template elements in a container named for the template. That makes them easy to find on the character sheet. The container can state can be [[toggled|Toggle State]] to see the effect of the template on the character.

## Save
Templates are separate files with a .gct extension. Save them in the User Library tree some place.

```File -> Save As...```\
```File -> Save```

## Delete
For an unsaved template
```Click 'x' on template tab```
For a saved template
```
Select the template in the [[Library Tree]]
<context menu> -> Delete
```

# Field Sets
Just like the character sheet:
* [[Traits]]
* [[Skills/Technique]]
* [[Spell]]
* [[Equipment]]
* [[Note]]

# Tool Bar
* View scale: As a percentage
* Apply: to apply to character sheet
  * None open: does nothing
  * One open: applies to the character sheet
  * More than one: asks which to use

# Related
[[Library Tree]]
