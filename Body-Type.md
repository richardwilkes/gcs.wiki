These are the elements of the damage location table. Body parts can be added, removed or changed. The data is stored [[unlinked|unlinked data]] with each character sheet.

The default is for a humanoid. Changing this is not a problem, unless you have a humanoid, in which case, leave it alone. On the other hand, if the character is a humanoid with six heads and one arm, or a giant octopus, feel free to add an remove parts.

Initial values are found in [[Default Body Type]] menu option.

# Usage

```Settings -> Body Type...```

The menu bar option is available when a [[Character Sheet]] is active. Changes must be saved.

# Tool Bar
* [[Save|Common icon#Save]] and [[Cancel|Common icon#Cancel]]
* [[Add|Common icon#Add]]: add an attribute
* [[Menu|Common icon#Menu]]
  * [[Export|Settings#Export]]...: Writes a JSON file with these values
  * [[Import|Settings#Import]]...: Reads a JSON file with these values
  * Any other options, which are saved [[Settings]] sets

# Fields
* Name: What the body type is called
* Roll: dice used for the location roll

For each attribute:
* ID: variable name
* Choice Name: displayed when selecting the location in as an option  (e.g.: equipment feature DR location)
* Table Name: Text label on damage table
* Slots: number range for dice roll (e.g.: 1-2 for 3d), slot total equals number of die faces.
* Hit Penalty: skill penalty if aiming at that spot. Yes, the groin is -3 for everyone.
* DR Bonus: Start damage resistance level
* Description: Any additional information concerning that particular bit. This text is a tooltip display for the electronic character sheet.

The [[trash|Common icon#Delete]] will remove individual body parts. Shouldn't that be a big axe?
The plus icon will add a sub table. In case you want micro-manage the bullets and have a sub roll to specify which tentacle.

# Parent
[[Character Sheet]]