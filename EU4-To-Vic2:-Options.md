These options are best set in the frontend, but the descriptions there are somewhat short and potentially cryptic. And every so often, it is useful to set them manually by editing configuration.txt and then running the converter manually. Here is some more detail on the different options.

###Europa Universalis 4 Directory  
A path on your computer where Europa Universalis 4 is installed. The converter uses this to look up the various localisations, country colors, the military unit strengths, the continents, the cultures, the religions, the regions, and the colonial regions.  
  
It will typically be in the Steam folder, and the frontend should find it automatically. When properly set in the configurations file, it should look something like the following.  
 
    EU4directory = "C:\Program Files (x86)\Steam\SteamApps\common\Europa Universalis IV"  

###Europa Universalis 4 Documents Directory  
A path on your computer where Europa Universalis 4 keeps temporary files. It is used to look up needed mods.  

It will typically be in My Documents, and the frontend should find it automatically. When properly set in the configurations file, it should look something like the following.  

    EU4DocumentsDirectory = "C:\Users\Stephen\Documents\Paradox Interactive\Europa Universalis IV"

###Crusader Kings 2 export directory
A path on your computer where Crusader Kings 2 keeps exported games. It is used to look up needed mods. If the game was not a CK2->EU4 conversion game, this does not need to be set.  

It will typically be in My Documents, and the frontend should find it automatically. When properly set in the configurations file, it should look something like the following.  

    CK2ExportDirectory = "C:\Users\Stephen\Documents\Paradox Interactive\Crusader Kings II\eu4_export\mod"

###Victoria 2 directory
A path on your computer where Victoria 2 is installed. It isused to look up a great many items for the converter.

If Victoria 2 was installed from Steam, it will typically be in the Steam folder, and the frontend should find it automatically. If Victoria 2 was not installed from Steam, it will be wherever the game was installed, and the frontend will need to be shown where it is. When properly set in the configurations file, it should look something like the following.  

    V2directory = "D:\Paradox Interactive\Victoria 2"

###Victoria 2 Documents directory
A path on your computer where Victoria 2 keeps temporary files. It is used to look up province adjacencies.  

It will typically be in My Documents, and the frontend should find it automatically. When properly set in the configurations file, it should look something like the following.  

    V2Documentsdirectory = "C:\Users\Stephen\Documents\Paradox Interactive\Victoria II"

###Victoria 2 Mod Directory
Used by the frontend to copy the converted mod so that you don't have to. Note that while Victoria 2 may have created a mod directory under My Documents, this needs to be set to the mod directory under the Victoria 2 install location.  

This setting does not get saved to configuration.txt.  

###Converter .exe
Used by the frontend to start the converter. It should be set automatically.  

This setting does not get saved to configuration.txt.  

###Save game
Used to instruct the frontend on which game to convert. It must contain the full path and the save game itself. If the EU4 Documents Directory has been set properly, the browse button should easily lead you to the save.  

This setting does not get saved to configuration.txt.  

###CK2Converted
This option is defunct and will be removed from future versions of the converter.  

###Vic2 Game Type
What version of Vic2 to convert to. Note that while many options are listed, only the HOD option is currently fully supported. HoD_NNM will hopefully be supported in the future, but Vanilla Vic2 and AHD will likely never be supported.

When properly set in the configurations file, this setting should look something like the following.  

    V2gametype = "HOD"

###Start Date
The date on which the Vic2 game is to start.  The default is January first 1836. Note that setting this to January first 1835 or before will, in all likelyhood, crash Victoria 2! Though with more modding, that could be a valid option.

When properly set in the configurations file, this setting should look something like the following.  

    start_date = 1836.1.1

###Reset Provinces
Provinces that are marked as 'resettable' in the province mappings will be reset to the vanilla Victoria 2 state. Most often used for 'decolonizing' western Africa.

When properly set in the configurations file, this setting should look something like the following.  

    resetProvinces = "no"

###Max Literacy
The maximum literacy a nation will start with. If a nation would otherwise convert with higher literacy, it will be capped to this value. The default is 100%. Note that setting this to less than 10% will begin to cause counter-intuitive behavior. See the [[literacy|EU4 To Vic2: Literacy]] wiki page for more information.  

This setting is in decimal notation, from 0.0 to 1.0. This matches how Victoria 2 stores literacy internally.

When properly set in the configurations file, this setting should look something like the following.  

    max_literacy = 1.0

###Remove type/Types of Landless Nations to Remove
Which landless nations to remove. The possible options are 
* None - all EU4 cores will be converted to Vic2. Nations that have no provinces and no cores will not be converted.  
* Dead - if a nation has no cores on provinces that share its primary culture, all of its cores will be removed and it will not be converted.  
* All - any nation with no provinces will have all of its cores removed, and will not be converted.  

The converter's method of handling landless nations is probably out of date given the differences in culture conversion between EU3 and EU4, and how cores fade over time in EU4. For that matter, we don't need to worry about converting too many nations as we did for most of EU3->Vic2's life. So it unlikely you will need to change this option from None, and it may be removed in future version of the converter.

When properly set in the configurations file, this setting should look something like the following.  

    Removetype = "none"

###Liberty Desire Threshold
Colonies with liberty desire above this value will convert as satellites of their overlord. Colonies with liberty desire below this value will be absorbed on conversion, but cores will remain. The default is 100%, meaning colonies are always absorbed.  

This is set from 0 to 100, to match how EU4 stores liberty desire. However, it has been reported that the converter does not calculate liberty desire properly, so even if this setting is changed, all colonial nations may be absorbed during conversion.

When properly set in the configurations file, this setting should look something like the following.  

    libertyThreshold = 100

###Convert pop totals
Whether or not the total population in a province should be determined from the EU4 game. By default, the total population in each province is unchanged from default Victoria 2 (though the culture, religion, and jobs of all the pops will be changed). If this is set to yes, then the pops will be moved throughout the world based on a number of factors. See the [[pop totals|EU4 To Vic2: Pop Totals]] wiki page for more details.  

When properly set in the configurations file, this setting should look something like the following.  

    convertPopTotals = "no"

##Previous Discussions  
[1](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-143#post-19416082) [2](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-143#post-19417077) [3](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-143#post-19417226) [4](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-143#post-19417262) [5](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-143#post-19422831)

##Links
[[EU4 To V2|EU4ToVic2]]  
[[Home]]