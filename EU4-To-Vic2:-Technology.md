##Conversion
Tech conversion is based on the default V2 tech progression at the 1836 start. In each tech category, the mean EU4-based tech level is calculated. Each nation's tech score is normalized on a per-category basis so that the mean tech level corresponds to zero and the highest tech level corresponds to 1. If the normalized tech score is greater than or equal to the specified level, it gets the specified technology.

There are three tech categories in EU4 and five in V2. Combinations of EU4 categories map to the V2 categories:  
Army: Military + Admin  
Navy: Military + Diplomacy  
Commerce: Admin + Diplomacy  
Culture: Diplomacy  
Industry: Military + Admin + Diplomacy  

As well, achieving certain idea levels count as Vic2 tech levels before the normalization happens. Each level of the idea (as well as taking the idea group) increases the pre-normalized tech number by the specified value. This is defined in idea_effects.txt.  

|Idea Group|Tech Affected|Amount Affected|
|---------|------|-----|
|Offensive|Army|0.25|
|Defensive|Army|0.10|

##Tech Thresholds
######Army
|Technology|Required Score|
|----------|--------|
|Flintlock Rifles|-1.0|
|Bronze Muzzle Loaded Artillery|-0.9|
|Post-Napoleonic Army Doctrine|-0.2|
|Army Command Principle|0.2|
|Military Staff System|0.6|
|Army Professionalism|1.0|

######Navy
|Technology|Required Score|
|----------|--------|
|Post-Nelsonial Thought|0|
|The Command Principle|0.036|
|Clipper Design|0.571|
|Naval Design Bureaus|0.571|
|Alphabetic Flag Signalling|0.571|
|Battleship Column Doctrine|0.857|
|Steamers|0.857|
|Naval Professionalism|1.0|

######Commerce
|Technology|Required Score|
|----------|--------|
|No Standard|Any|
|Guild Based Production|-0.777|
|Private Banks|-0.555|
|Early Classical Theory|-0.333|
|Freedom of Trade|-0.277|
|Stock Exchange|0.333|
|Ad Hoc Money Bill Printing|0.777|
|Market Structure|0.777|
|Late Classical Theory|1.0|

######Culture
|Technology|Required Score|
|----------|--------|
|Classicism and Early Romanticism|Any|
|Late Enlightenment Philosophy|Any|
|Enlightenment Thought|-0.333|
|Malthusian Thought|0.333|
|Introspectionism|0.333|
|Romanticism|0.666|

######Industry
|Technology|Required Score|
|----------|--------|
|Water Wheel Power|-1.0|
|Publishing Industry|-0.714|
|Mechanized Mining|-0.143|
|Basic Chemistry|-0.143|
|Practical Steam Engine|0.143|
|Experimental Railroad|0.428|
|Mechanical Production|0.714|
|Clean Coal|1.0|

##Previous Discussions
[1](http://forum.paradoxplaza.com/forum/showthread.php?707362-The-EU4-to-V2-Converter-Project&p=16830022&viewfull=1#post16830022) [2](http://forum.paradoxplaza.com/forum/showthread.php?707362-The-EU4-to-V2-Converter-Project&p=17090399&viewfull=1#post17090399) [3](http://forum.paradoxplaza.com/forum/showthread.php?707362-The-EU4-to-V2-Converter-Project&p=17109627&viewfull=1#post17109627) [4](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-103#post-18672860) [5](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-103#post-18675123) [6](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-104#post-18677606) [7](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-104#post-18679741) [8](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-104#post-18680119) [9](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-138#post-19262443) [10](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-140#post-19288725) [11](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-142#post-19415641)

##Links
[[EU4 To V2|EU4ToVic2]]  
[[Home]]