Docs Exporter is a Godot plugin compatible with Godot 3.2.x aimed at building and exporting documentation directly from your code to a GitHub wiki and/or a Hugo site.

It is inspired by and partly based on [GDQuest's docs maker](https://github.com/GDQuest/gdscript-docs-maker) but works entirely inside Godot, and tries to follow Godot's official docs styling for exported pages.

## Installation
There are some different ways of installing the plugin. The easiest one is downloading it from Godot's Asset Library directly from your project. 

_Image of Godot with Asset Library Button highlighted_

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

## Documenting your code

So before you export any documentation, first your code needs to be documented! And that is simple and easy! Just add comments on the lines directly above any variable, constant, enum, signal or function declaration that you want to document! 

_Image with examples_

These comments will be gathered together with the signatures of these declarations and transformed into a documentation similar to what you see in the official docs. 

It's important to note though that **only scripts with a class_name defined gets their documentation generated and exported**.

### Links

You can create links between your documentation pages by simply doing `[YourClassName]` or links to Godot's official documentation by doing for example `[AnimationSprite]`. You can also link to any point inside the same file by doing for example `[function_name]` or to any point in another file by doing `[YourClassName.function_name]`.

### File description and Categories

To add a "description" for a class, put the comments at the very top of the file, even above the tool keyword if you're using it.

_Image with example_

Also in the "description" comments, you can use the `# @category: your_category` to organize the exported code into folders and group them. You can have subcategories by adding a slash like `# @category: your_category/your_subcategory`

_Image with examples_

When exporting to GitHub wikis, these categories will only be used to organize the links in the sidebar

_Image_

But when exporting to Hugo, each category will get it's own page, with it's own description and table of contents, and you'll also have the option to order them in the navigation menu, using the Docs Exporter tab and the weight options.

_Image_

But how do you use the Docs Exporter Tab? That's easy too, and it's next!

## Exporting your documentation

_Image of an empty Docs Exporter Tab_

The Docs Exporter tab has three sections, the first one will look inside your project and generate a json file with your code reference. The other two will take this json, format it into many markdown pages, creating links between the pages, and also links back to Godot's official documentation when applicable, organize the files into categories if you're using them and export them to a destination of your choosing.

### Generating the json

For the first one, the json Section, you need to choose which folder or folders of your project you want to scan, then which kind of files you want to filter for, if the scan should be recursive (scan subfolders) or not, and finally, where to save the result. 

If you're using git, the addon folder already has a .gitignore to ignore a reference.json file, so you can save there if you want.

After setting all that, click on "Generate Json Reference" button.

_Image of Docs exporter with Json tab filled up_

### Exporting to GiHub Wiki
After generating the Json, if you want to export to a GitHub Wiki, just choose to which folder you want to export the markdown files, and press "Export GitHub Wiki Docs Pages". 

I usually include at least a "Home" page in the GitHub wiki besides the code reference, so I use the "Prepend to Sidebar" field to link all the pages in the GitHub wiki that are not auto-generated by the plugin.

_Image of Docs Exporter with Github Section filled up._

Whenever you update your code or your comments, generate the json again and export the documentation again. That's it!

If you need help with setting up GitHub wiki or cloning it locally take a look at the [official documentation](https://docs.github.com/en/free-pro-team@latest/github/building-a-strong-community/adding-or-editing-wiki-pages#cloning-wikis-to-your-computer)

### Exporting to Hugo

After generating the Json, if you want to export to Hugo, just choose to which folder you want to export the markdown files, and press "Export Hugo Docs Pages" button. For hugo it's best if you don't simply export directly into the "content" folder, but rather in a sub-folder in there, like "content/reference" or something of the like. 

Also if you're using categories in your documentation, you can click "Build Categories Db" button before exporting, and all the categories you're currently using will appear for you to customize their weights and descriptions.

_Image of Hugo section filled_

Whenever you update your code or your comments, generate the json again and export the documentation again. That's it!

Some useful links if you need help setting up a Hugo site:
- [Hugo Docs - Quick Start](https://gohugo.io/getting-started/quick-start/)
- [Hugo Docs - Setting up Github pages](https://gohugo.io/hosting-and-deployment/hosting-on-github/)
- [Hugo Learn Theme - a good theme for documentation](https://learn.netlify.app/en/)

## Help and Support
I hope this plugin is useful and helps you out in any way. If you encounter any bugs, or need help with something in the plugin, please open an [issue on GitHub](https://github.com/eh-jogos/eh_DocsExporter/issues)!

If you liked the project and want to contribute to it, feel free to send me a message or send in a pull request! Also this project is under MIT License, so use it however you want, in any commercial projects, and if possible, link back to this page or to it's GitHub project page.

If you liked the project and want to support it, consider tweeting about it or recommending it to friends who might find this plugin useful!

Also, just a message saying thanks or showing off the cool docs you exported with this plugin does a great deal to make me know this is useful to someone else, which do makes me happy! 

But if you want to support it with small donations, you can [buy my game on steam](https://store.steampowered.com/app/1315250/Escape_from_the_Cosmic_Abyss/), send me a tip on [ko-fi](https://ko-fi.com/eh_jogos) or take a look at my patreon!
