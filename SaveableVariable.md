# Description
Base abstract class for savable variables. Used with Save Object to save and load data.
# Member Functions
## void OnClearSave()
Clear the saved data
## string OnSaveData()
Converts runtime data to a string to be saved
* Returns: String of runtime data
## void OnLoadData(string data)
Parses string of data into runtime data
* Param: data - Data to be loaded 
