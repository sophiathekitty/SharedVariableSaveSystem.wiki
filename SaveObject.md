Implements: [ScriptableObject](https://docs.unity3d.com/ScriptReference/ScriptableObject.html) 
# Description
Holds a set of references to Savable Variables.
# Properties
## _string_ saveFileName
The filename to be used for the save file
## _string_ saveFilePath
The path to the save file
## _string_ savePath
Combines the save path and filename
## _bool_ hasSave
Whether or not a save file exists
## _List&lt;[SavableVariable](SavableVariable)&gt;_ data
List of the savable variables to save

***

# Methods
## _void_ SaveData()
Saves the data
## _void_ LoadData()
Loads the data
* Returns: String of runtime data
## _void_ clearSaveData()
Reset data
