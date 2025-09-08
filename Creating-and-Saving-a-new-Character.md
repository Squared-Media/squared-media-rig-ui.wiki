## Import the sample character
<img width="285" height="274" alt="image" src="https://github.com/user-attachments/assets/6538b4f6-c648-4cb6-9ce7-f23061e93e05" />

in a fresh blend file, use the `Import Rig` button to import the default Rig
make sure the mode is set to "append" for this (can be changed in the preferences)
You may have to refresh the List first.

## Customizing your character

to start customizing your character, make sure its rig is selected. Then under the Skin section you can make changes to the default configuration of the character

Important! Some settings will only be visible in material preview mode!


### advanced modifications
We support almost all changes you make in this file. 
If you modify shaders, please make sure to not re-name or delete existing nodegroups. They are required for UI functionality. If they are deleted, the UI may be partially broken and I cannot guarantee a working addon.

If you want to modify the mesh, please keep in mind that the shapekeys will not adapt to your changes by default

You may also add new collections as long as they are under the `SQM_CH_Default Rig` collection. 
If you want to make use of the `Name your character` function, please prefix the collection with the current characters name (default is "SQM-Default")


## Naming your character
When you are done customizing your character, select it and click the  `Name Your Character!` button and give it a name. Make sure you do not remove the prefix `SQM_CH_`* from the parent collection. It is required for the addon to find it

*_you can set a custom prefix in the settings_ 

## Saving your character to the list
If you want to re-use your characters in further animations, make sure to create a dedicated folder for your characters. Then go into the `settings > Add-ons > Sqmared Media Pro Rig` and set the Library Path to your characters Folder
<img width="503" height="333" alt="image" src="https://github.com/user-attachments/assets/5e053226-7b4b-474c-9261-751357170114" />

I also recommend when using existing characters, to set the Import Method to `Link`. This will link your character into the scene instead of appending, create a library override and allow for seamless updates if any changes are made to the character 