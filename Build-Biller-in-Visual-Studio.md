# Downloads
Download the following projects:
* [Biller.App](https://github.com/BillerFaktura/Biller.App)
* [Biller.Core](https://github.com/BillerFaktura/Biller.Core)
* [Biller.Controls](https://github.com/BillerFaktura/Biller.Controls)
* [Biller.XDatabase](https://github.com/BillerFaktura/Biller.XDatabase) (for the database)

Additionally you can download following plugins
* [Biller.OrderTypes](https://github.com/BillerFaktura/Biller.OrderTypes) (to create and read invoices, offers and dockets)

Unpack the Biller.App package and insert the other ones in that way, they fit the project tree (open the project in VS and see the properties page of a subproject to get the correct project path).

# Nuget
Click a function called like "Activate nuget package restore" when you rightclick the whole project in VS
![](http://i.imgur.com/yWsQXPg.jpg)

# Other Assemblies
In the folder "Assemblies" is a zip-Archiv with other dependencies. Extract them so, that the "Microsoft.WindowsAPICodePack.dll" is right in the "Assemblies" where the zip is.

# Build
Build Biller.Controls and Biller.Core first. After that delete the TestWindow.xaml file in the Biller.App project. Now you can build the Biller.App project.
If you downloaded the plugins as well, they can be build afterwards. Keep in mind that you have to copy @Biller.dll from the plugin-project-bin-folder to the Biller.App-bin-folder