For the longest time the details on how to edit the map were kept close to the vest, so to speak, in order to prevent copy-cats from lifting the game code to run their own. Realistically, more people running it helps the project, especially if they all use the same code base (which the game actually has code for supporting multiple rulesets, even if just a little).

That established, the game itself stores the map as PostGIS data, while the map itself is displayed from a QGIS Server instance. The actual display is handled in game by an older version of OpenLayers.

If, and this is a big if, if you wanted to edit the game world to resize it, the best bet is to look at the $world array in [/src/Service/Geography.php](https://github.com/lemcomm/ReMaF/blob/main/src/Service/Geography.php) for the current map sizes, then search and replace any instances of those both in the game and in the QGIS Server data.

If you just want to edit the map itself, we recommend downloading and install a QGIS Client on your local computer and pointing it at a local instance of the map you're trying to make.

In the future it's entirely possible we'll have a tool for importing/exporting map data to something akin to a JSON file.