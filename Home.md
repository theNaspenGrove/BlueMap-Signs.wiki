Welcome to the BlueMap-Signs wiki!
This plugin is an add-on to the [BlueMap](https://github.com/BlueMap-Minecraft/BlueMap) mapping plugin that allows for users to create markers with signs using a very simple format.

It's designed to be mostly plug and play and uses the BlueMap API to create the markers. To create markers, players will need the permission `BlueMap-Signs.createPOI` and to write out a sign as listed below.

[mark]  
\<name\>  
\<icon\>  
\<MarkerSet\>

The first line can be changed in the configuration file, tough I would recommend not changing it after having already made markers in the world as they will have to be manually removed. 

The second line is the name of the icon as it appears on the map. It can contain spaces and fill the full length of the line.

The 3rd line is an optional line to add a custom Icon to the marker. To see how you can add custom icons to use see [this page](https://github.com/theAspenGrove/BlueMap-Signs/wiki/Icons). 

The 4th line is where you can define a Marker Set to place the new marker into. Marker Sets can be managed by the plugin with the commands on [this page](https://github.com/theAspenGrove/BlueMap-Signs/wiki/Marker-Sets). If no Marker Set is defined, the marker will be placed in the default Marker Set that's defined in the Config.yml