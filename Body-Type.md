These are the elements of the damage location table. Body parts can be added, removed or changed. The data is stored [[unlinked|unlinked data]] with each character sheet. This is also used in places like armor location and DR values.

The default is for a humanoid. Changing this is not a problem, unless you have a humanoid, in which case, leave it alone. On the other hand, if the character is a humanoid with six heads and one arm, or a giant octopus, feel free to add an remove parts.

Initial values are found in [[Default Body Type]] menu option.

# Usage

```Settings -> Body Type...```

The menu bar option is available when a [[Character Sheet]] is active. Changes must be saved.

# Tool Bar
* [[Save|Common icon#Save]]
* [[Cancel|Common icon#Cancel]]
* [[Reset|Common icon#Reset]]
* [[Menu|Common icon#Menu]]
  * [[Export|Settings#Export]]...: Writes a JSON file with these values
  * [[Import|Settings#Import]]...: Reads a JSON file with these values
  * Any saved [[Settings]] sets

# Fields
* Name: What the body type set is called
* Roll: dice used for the location roll

For each body part:
* ID: variable name, must be unique within each group
* Choice Name: displayed when selecting the location in as an option  (e.g.: equipment feature DR location)
* Table Name: Text label on damage table
* Slots: number range for dice roll (e.g.: 1-2 for 3d), slot total equals number of die faces.
* Hit Penalty: skill penalty if aiming at that spot. Yes, the groin is -3 for everyone.
* DR Bonus: Start damage resistance level
* Description: Any additional information concerning that particular bit. This text is a tooltip display for the electronic character sheet.

## Tools
For the entire body set:
* [[Add|Common icon#Add]]: add a body part (next to name)

For each body part:
* [[Handle|Common icon#Order]] to reorder body parts, which sounds worse than it is (click and drag).
* [[Trash can|Common icon#Delete]] to delete body parts. Shouldn't that be a big axe?
* [[Plus|Common icon#Add]] to sub-body parts. In case you want micro-manage bullets and roll again for specific tentacles.

Sub-parts are grouped to create sub-tables for additional rolls. Other than the damage location table, which is indented, all body parts are on a single list. Provide enough "Choice Name" context to find the right part.

# Parent
[[Character Sheet]]