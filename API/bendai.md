# Core API

### `Bendai.constructor(scripts)`
Takes an array of script names to load.

### `Bendai.notify(title, message)`
Wrapper around the `gritter` library to provide Growl like notifications.

### `Bendai.showError(errorText)`
Uses `Bendai.notify` for displaying errors.

### `bendai.loadScripts()`
Loads up the scripts specified in the constructor.  

## Private members

### `bendai.startGame()`
Called once all the scripts and the DOM is loaded.

### `bendai.loadParty()`
Loads a predefined party at the moment.