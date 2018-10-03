Implements:  [ScriptableObject](https://docs.unity3d.com/ScriptReference/ScriptableObject.html) > [SavableVariable](SavableVariable) > [SharedVariable](SharedVariable), [ISerializationCallbackReceiver](https://docs.unity3d.com/ScriptReference/ISerializationCallbackReceiver.html)
# Description
Scriptable Object for storing Vector3
* type param: &lt;Vector3&gt; generic cast as float
# [SharedVariable](SharedVariable) Properties
## float InitialValue
The default value for the variable
## float RuntimeValue {get; set;}
Run time value for the variable
# [SavableVariable](SavableVariable) Properties
## bool Loaded
Set to true if data has been loaded
# [ISerializationCallbackReceiver](https://docs.unity3d.com/ScriptReference/ISerializationCallbackReceiver.html) Methods
## void OnAfterDeserialize
Applies the default value to the run time value after deserialization.
* This should happen after changing the default values in the inspector. It will also apply the default value when the game starts.
* Required for ISerializationCallbackReceiver
## void OnBeforeSerialize()
Does nothing
* Required for ISerializationCallbackReceiver
# [SavableVariable](SavableVariable) Methods
## void OnClearSave()
Clear the saved data
## string OnSaveData()
Converts runtime data to a string to be saved
* Returns: String of runtime data
## void OnLoadData(string data)
Parses string of data into runtime data
* Param: data - Data to be loaded 