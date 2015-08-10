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

###CK2Converted
This option is defunct and will be removed from future version of the converter.  

###Vic2 Game Type
What version of Vic2 to convert to. Note that while many options are listed, only the HOD option is currently fully supported. HoD_NNM will hopefully be supported in the future, but Vanilla Vic2 and AHD will likely never be supported.

When properly set in the configurations file, this setting should look something like the following.  
    V2gametype = "HOD"

###Start Date
The date on which the game is to start.  Default: 1835.12.1
WARNING: start_date at or prior to 1835.1.1 will, in all likelyhood, crash Victoria!
	start_date = 1836.1.1

	# Reset Provinces: Whether or not to reset resettable V2 provinces
	resetProvinces = "no"

	# The maximum literacy a nation will start with. Default 100%
	max_literacy = 1.0

	# Remove type: Which landless nations to remove. Possible values:
	#	none	remove none of them
	#	dead	remove ones without cultural backing
	#	all	remove all of them
	# Note: if there are not enough V2 tags, some or all of these will be done anyway
	Removetype = "none"

	# Liberty Desire Threshold: The threshold value for when colonies are not absorbed. Default 100% (colonies always absorbed)
	libertyThreshold = 100

	# Convert pop totals: whether or not the total population in a province should be determined from the EU4 game
	convertPopTotals = "no"

##Previous Discussions  
[1](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-143#post-19416082) [2](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-143#post-19417077) [3](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-143#post-19417226) [4](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-143#post-19417262) [5](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-143#post-19422831)

##Links
[[EU4 To V2|EU4ToVic2]]  
[[Home]]