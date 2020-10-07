# Installation

There are some different ways of installing the plugin. The easiest one is downloading it from Godot's Asset Library directly from your project. 

![Image of Godot with Asset Library Button highlighted](images/assetlib_button.png)  

Click the Asset Library button inside the editor and in the search field begin typing eh_DocsExporter to find it.

_Image of a search done in the Asset Library with eh_DocsExporter as a result_

After clicking on it, click on the download button and a bar with the downloading plugin will appear at the bottom of the AssetLib

_Image of Plugin popup page_
_Image of downloaded plugins possibly side by side_

After it finishes downloading click install. It will bring up a list of files it will import.
You don't need to import the files outside of the "addons" folder, your project should already have it's own and README and LICENSE files.

_Image of File Importing window_

Also if you downloaded any other plugin by me chances are you already have a eh_jogos.shared_variables folder (at the bottom of the list). These are scripts for Custom Resources I reuse in projects and you can ignore any conflicts in this folder, and just import the files that are new to this plugin, if there are any. Or if you're in doubt you can safely overwrite all the files in it by importing them again

_Image of File Importing window showing shared variables folder_

After installation go to Project > Project Settings > Plugin and enable the plugin

_Image of Plugins tab_

After you enable it, a new tab will appear named Docs Exporter and that's it for installation!

_Image of Docs Exporter Tab_ 

Alternatively, you can just download this repository as a zip, and extract it and copy the addons folder into your project, or clone this repository into your project as a sub-module.

After either, go to Project > Project Settings > Plugin and enable the plugin
