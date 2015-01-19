## About

The textAngularManager is a module that is used to setup, retrieve and modify textAngular instances and can be used outside of textAngular itself. If you wanted to create your own toolbar that hooks in, here's the place to do it.

### Functions

* **registerEditor: function(name, scope, targetToolbars)**<br/>
Register an editor and the toolbars that it is affected by or linked to.<br/>
**name**: A string name that must be unique.<br/>
**scope**: The scope to initialise the editor on.<br/>
**targetToolbars**: An array of strings that are the names of toolbars that have or will be added to textAngularManager via `registerToolbar`<br/>
**RETURNS**: An object with the following signature:<br/>
```js
{
    disable: function(), // disable all linked toolbars
    enable: function(), // enable all linked toolbars
    focus: function(), // this should be called when the editor is focussed
    unfocus: function(), // this should be called when the editor becomes unfocussed
    updateSelectedStyles: function(selectedElement), // update the active state of all buttons on linked toolbars
    sendKeyCommand: function(event), // this searches through the tools on linked toolbars and applies the action of the tool if one is found with a matching keyCode
    triggerElementSelect: function(event, element), // search through the taTools to see if a match for the tag selected is present, if there is, see if the tool is on a registered toolbar and not disabled, if so apply the elementSelect action.
}
```
* **retrieveEditor: function(name)**<br/>
Retrieves the editor object of the named editor.<br/>
**name**: A string of the editors name.<br/>
**RETURNS**: An object with the following signature:<br/>
```js
{
    scope: Object, // the scope that the toolbar was registered with
    toolbars: Array, // the array of toolbar names that was passed to the register function
    _registerToolbar: function(toolbarScope), // registers a toolbar to act on the editor by passing the scope of the toolbar
    editorFunctions: Object // the same object that is returned from `registerEditor`
}
```

* **unregisterEditor: function(name)**<br/>
Removes an named editor from the manager.<br/>
**name**: A string of the editors name.<br/>
**RETURNS**: Null

* **registerToolbar: function(scope)**<br/>
Registers a toolbar such that it can be linked to editors.<br/>
**scope**: The scope of the editor, this needs to have a `name` key on it that is unique amongst toolbars.<br/>
**RETURNS**: null<br/>

* **retrieveToolbar: function(name)**<br/>
Retrieve toolbar by name, largely used by testing suites only
**name**: A string of the toolbars name.<br/>
**RETURNS**: The scope of the toolbar as passed into `registerToolbar`

* **retrieveToolbarsViaEditor: function(name)**<br/>
Retrieve toolbars by editor name, largely used by testing suites only<br/>
**name**: A string of the editors name.<br/>
**RETURNS**: An array of toolbar scopes as passed into `registerToolbar` that have been linked to the named editor

* **unregisterToolbar: function(name)**<br/>
Removes an named toolbar from the manager.<br/>
**name**: A string of the toolbars name.<br/>
**RETURNS**: Null

The following functions rely on the [`updateToolDisplay`](https://github.com/fraywing/textAngular/blob/master/lib/main.js#L1005-L1049) and [`addTool`](https://github.com/fraywing/textAngular/blob/master/lib/main.js#L1034-L1049) functions that should be defined on all toolbars.

* **updateToolsDisplay: function(newTaTools)**
Pass a partial object of the taTools, this allows us to update the tools on the fly, will not change the defaults.<br/>
**newTaTools**: An Object with the same setup as the taTool object in passed to the taRegisterTool [textAngularSetup](https://github.com/fraywing/textAngular/blob/master/src/textAngularSetup.js#L166-L175). For Example adding the html tool: `taRegisterTool("html", {iconclass: 'fa fa-code' ...});` would be equivalent to `updateToolsDisplay({"html": {iconclass: 'fa fa-code' ...}});`<br/>
**RETURNS**: null

* **resetToolsDisplay: function()**<br/>
This function resets all toolbars to their default tool definitions<br/>
**RETURNS**: null

* **updateToolDisplay: function(toolKey, _newTool)**<br/>
Update a tool on all toolbars<br/>
**toolKey**: A string that is the name the tool was originally registered with<br/>
**_newTool**: An object that represents the new values of the tool

* **resetToolDisplay: function(toolKey)**<br/>
Resets a tool to the default/starting state on all toolbars<br/>
**toolKey**: A string that is the name the tool was originally registered with

* **updateToolbarToolDisplay: function(toolbarKey, toolKey, _newTool)**<br/>
Update a tool on a specific toolbar<br/>
**toolbarKey**: The name of the targeted toolbar<br/>
**toolKey**: A string that is the name the tool was originally registered with<br/>
**_newTool**: An object that represents the new values of the tool

* **resetToolbarToolDisplay: function(toolbarKey, toolKey)**
Reset a tool on a specific toolbar to it's default starting value<br/>
**toolbarKey**: The name of the targeted toolbar<br/>
**toolKey**: A string that is the name the tool was originally registered with

* **removeTool: function(toolKey)**<br/>
Removes a tool from all toolbars and it's definition<br/>
**toolKey**: A string that is the name the tool was originally registered with

* **addTool: function(toolKey, toolDefinition, group, index)**<br/>
This will add the passed tool definition to all toolbars.<br/>
**toolKey**: A string that is the name the tool was originally registered with<br/>
**toolDefinition**: An object that represents the new values of the tool<br/>
**group**: The button group in the default toolbar that the tool should be added to, *Default* Last group in toolbar<br/>
**index**: The index in the group that the tool should be inserted, *Default* Appends to the group.

* **addToolToToolbar: function(toolKey, toolDefinition, toolbarKey, group, index)**<br/>
Adds a Tool as in `addTool` function but only to one toolbar not all.<br/>
**toolKey**: A string that is the name the tool was originally registered with<br/>
**toolDefinition**: An object that represents the new values of the tool<br/>
**toolbarKey**: The name of the targeted toolbar<br/>
**group**: The button group in the default toolbar that the tool should be added to, *Default* Last group in toolbar<br/>
**index**: The index in the group that the tool should be inserted, *Default* Appends to the group.

* **refreshEditor: function(name)**<br/>
This is used when externally the html of an editor has been changed and textAngular needs to be notified to update the model. This will call a $digest if not already happening.<br/>
**name**: A string of the editors name.