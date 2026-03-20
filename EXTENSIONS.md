# Quickstart


# Structure
Place the GForge extension into the `extensions` folder, and use the following structure:

`extensions/`  
&nbsp;&nbsp;`...`  
&nbsp;&nbsp;`<extension_folder>/`  
&nbsp;&nbsp;&nbsp;&nbsp;`manifest.json`  
&nbsp;&nbsp;&nbsp;&nbsp;`render_controllers/` (optional)  
&nbsp;&nbsp;&nbsp;&nbsp;`compile_scripts/` (optional)  
&nbsp;&nbsp;&nbsp;&nbsp;`themes/` (optional)  

## Manifest
A manifest is essential to an extension.

# Actions
Actions are made up of 2 files: a JSON render controller, and a JavaScript compile script. The render controller gives the action an identifying `type`, its place in the toolbox, and describes its layout and substance in the workspace. The script is the code to run when the action is compiled. Both are necessary to avoid errors.

To avoid confusion later, give both the render controller and the script the same name with their respective file extensions. For example, `render_controllers/my_custom_ext.json` and `compile_scripts/my_custom_ext.js`. 

## Render Controllers
The render controller contains the following keys:

* `type` - The action's identifier. GForge prepends the extension namespace internally to prevent it from conflicting with packaged actions, but it must be unique across the extension. The type tells GForge what compile script to load; make sure they are identical.  
* `label` - The name of the action in the toolbox and by default in the workspace. It can be overridden within the `workspace_controller`.  
* `description (optional)` - If present, the action will include an info button within the workspace that displays the description when clicked.  
* `toolbox_controller` - Describes the action as it is within the toolbox. Must contain a `group` key, and can have optional `tooltip`, `background_color`, and `color` options.  
* `workspace_controller` - Describes the action as it is within the workspace. Must contain a `blueprint` key, and can have optional `label`, `background_color`, and `color` options.

#### The Basics

## Compile Scripts