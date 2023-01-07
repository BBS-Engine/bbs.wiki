BBS supports loading Blockbench models by exporting them with a custom plugin.

## Features

The format that the custom plugin exports supports decent chunk of Blockbench's features. Following known features that **are not supported**: extra animation options (including different loop modes, anim time update, blend weight, etc.), meshes, texture meshes, locators and null objects, and multiple textures per model. 

Following features are know **to be supported**:

* Cubes with support for Box or per-face UV modes
* Groups, their rotation and pivots
* Animations, including linear and smooth interpolations, and math expressions (**without shorthand**, i.e. `v.query_time`)

## Installation

Download this [plugin](https://raw.githubusercontent.com/mchorse/bbs/master/bbs_exporter.js) (by saving as). In Blockbench, click `File > Plugins`, click the first icon that looks like 📄 near ☁ icon. Pick the downloaded `.js` file, and the plugin should appear in the installed list.

## Exporting

Once the plugin is installed, you can export your model via `File > Export > Export BBS model`:

1. Press **Confirm** button.
2. Go to BBS' game folder, which you can open by pressing Escape and then Numpad 0 (or click the most top icon in the left sidebar).
3. Press **App** in the left sidebar.
4. Press **Open game folder...**.
5. Go to `assets/models/` (create these folders if they don't exist) within popped up file browser winodw.
6. Create a folder with any name (the folder's name will be model's ID). 
7. Save the file exactly as `model.bbs.json`.
8. In Blockbench, export the texture as well to the same folder exactly as `model.png`.

After that, the model should appear next time you open one of the form picker menus.