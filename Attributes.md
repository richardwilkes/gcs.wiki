Here you can change, add or delete character attributes. Like all character data, it is [[unlinked|unlinked data]] and stored with each character sheet. Doing anything here will alter the default GURPS attribute system. You probably should just click Reset and close the panel.

If you still want make changes, continue here ...

Initial values are found in [[Default Attributes]].

# Usage
```Settings -> Sheet Settings ...```

The menu bar option is available when a [[Character Sheet]] is active. Changes must be saved.

# Tool Bar
* [[Save|Common icon#Save]]
* [[Cancel|Common icon#Cancel]]
* [[Add|Common icon#Add]]: add an attribute
* [[Reset|Common icon#Reset]]
* [[Menu|Common icon#Menu]]
  * [[Export|Settings#Export]]...: Writes a JSON file with these values
  * [[Import|Settings#Import]]...: Reads a JSON file with these values
  * Any saved [[Settings]] sets

# Fields
* ID: variable name, must be unique
* Attribute type: variable type
  * Numbers (integer or decimal)
  * Separators (horizontal bars)
  * Pool (range of numbers)
* Short Name: the name, but shorter
* Full Name: the short name, but longer
* Base Value: where it starts out
* Cost per Point: increment/decrement cost
* SM Reduction: Size modifier change

## Tools
Each attribute also has a set of tool icons.
* [[Handle|Common icon#Order]] to reorder the attributes (click and drag).
* [[Trash can|Common icon#Delete]] to delete the attribute.
* [[Plus|Common icon#Add]] to add a pool threshold (range limit), if the type is "Pool".

# Parent
[[Character Sheet]]
