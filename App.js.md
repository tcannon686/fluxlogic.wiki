## Functions
- PageChanger
- TabPanel
- App

## PageChanger (props)


## TabPanel (props)


## App()
### Arrow Functions
- **downloadProject()** : Downloads the current circuit as a JSON file for the user to keep.
- **uploadProject()** : Uploads compatible JSON files to reload previously saves circuits.
- **selectAll()** : Selects all existing gates on the page.
- **copy()** : Stores all selected gates into a copied gate state.
- **paste()** : Pastes all gates in the copiedgates state onto the current page.
- **onPlayButtonClicked()** : Checks the *isPlaying* boolean which either stops or starts the simulation.
- **deleteSection** : Filters through all the gates on the page and removes the ones that are currently selected. 