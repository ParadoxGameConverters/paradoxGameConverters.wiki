There are three possible sets of reforms: social reforms, political reforms, and uncivilized nation reforms.

####Social Reforms
Social reforms are not converted, and all nations start with no social reforms.

####Political Reforms
Each reform is decided by a country's 'score' for that reform type. The score starts by looking at the upper house composition, which is rated from -1 (reactionaries and no liberals) to 1 (liberals and no reactionaries). This is multiplied by a constant, then added to another constant. See this table for the exact constants.

|Reform Type|Multiplicative Constant|Additive Constant|
|-----------|-----------------------|-----------------|
|Vote Franchise|9.5|10|
|Upper House Composition|4.5|5|
|Voting System|3|4|
|Public Meetings|12|10.5|
|Press Rights|24|0|
|Trade Unions|1.0|0|
|Political Parties|2.0|0|

So the voting franchise score is 

    vote_franchise == (9.5 * Upper House Factor) + 10

For trade unions, this score is then multiplied by a constant determined by the (Victoria 2) government type.

|Government Type|Constant|
|---------------|--------|
|absolute monarchy|0.0|
|democracy|5.0|
|presidential dictatorship|1.0|
|hms government|2.0|

Government type either adds a constant, multiplies by a constant, or sets the reform to a certain value.

|Government Type|Slavery|Vote Franchise|UH Composition|Voting System|Public Meetings|Press Rights|Trade Unions|Political Parties|
|---------------|-------|--------------|--------------|-------------|---------------|------------|------------|-----------------|
|absolute monarchy"|+ 0|= -1|= 0|+ 1|+ 2.5|- 16|+ 0|+ 4|
|democracy|+ 0|+ 0|- 5|- 1|= 20|* 10000000|- 0.26|+ 1.0|
|presidential dictatorship|+ 0|= -1|= 0|- 2|+ 2.5|+ 2|* 10000000|+ 0.14|- 4.0|
|hms government|+ 0|+ 0|+ 0|+ 1|= 20|+ 8|+ 0.14|+ 1.5|

Finally, this score is compared to various numbers to see which reform applies.

|Vote Franchise Option|Required Score|
|---------------------|--------------|
|universal voting|20|
|universal weighted voting|15|
|wealth voting|10|
|wealth weighted voting|5|	
|landed voting|0|
|none voting||

|Upper House Option|Required Score|
|------------------|--------------|
|population equal weight|10|
|state equal weight|5|
|appointed|0|
|party appointed||

|Voting System Option|Required Score|
|-------------|--------------|
|proportional representation|10|
|jefferson method|5|
|first past the post|0|

|Public Meetings Option|Required Score|
|----------------------|--------------|
|yes meeting|10|
|no meeting||


	if (press_rights >= 8)
	{
		fprintf(output, "press_rights=free_press\n");
	}
	else if (press_rights >= -8)
	{
		fprintf(output, "press_rights=censored_press\n");
	}
	else
	{
		fprintf(output, "press_rights=state_press\n");
	}

	if (trade_unions >= 1.0)
	{
		fprintf(output, "trade_unions=all_trade_unions\n");
	}
	else if (trade_unions >= 0.01)
	{
		fprintf(output, "trade_unions=non_socialist\n");
	}
	else
	{
		fprintf(output, "trade_unions=no_trade_unions\n");
	}

	if (political_parties >= 0.0)
	{
		fprintf(output, "political_parties=non_secret_ballots\n");
	}
	else if (political_parties >= -0.66)
	{
		fprintf(output, "political_parties=gerrymandering\n");
	}
	else if (political_parties >= -0.75)
	{
		fprintf(output, "political_parties=harassment\n");
	}
	else
	{
		fprintf(output, "political_parties=underground_parties\n");
	}

####Uncivilized Nation Reforms

##Previous Discussions
[1](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-15#post-16830022) [2](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-17#post-16896474)
[3](http://forum.paradoxplaza.com/forum/showthread.php?707362-The-EU4-to-V2-Converter-Project&p=17116144&viewfull=1#post17116144) [2](http://forum.paradoxplaza.com/forum/showthread.php?707362-The-EU4-to-V2-Converter-Project&p=17157837&viewfull=1#post17157837) [4](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-43#post-17403818) [5](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-43#post-17403857) [6](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-43#post-17403888) [7](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-43#post-17403913) [8](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-43#post-17404098) [9](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-43#post-17404199) [10](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-43#post-17404435) [11](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-43#post-17404785) [12](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-44#post-17404909) [13](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-44#post-17405767) [14](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-44#post-17408630) [15](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-44#post-17410263) [16](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-44#post-17410353) [17](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-44#post-17410433) [18](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-44#post-17417689) [19](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-45#post-17432870) [20](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-45#post-17432938) [21](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-46#post-17439295) [22](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-47#post-17444374) [23](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-47#post-17444548) [24](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-47#post-17444696) [25](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-47#post-17444782) [26](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-51#post-17594191) [27](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-51#post-17615270) [28](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-52#post-17625093) [29](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-52#post-17637073) [30](https://forum.paradoxplaza.com/forum/index.php?threads/the-eu4-to-v2-converter-project.707362/page-102#post-18670756)

##Links
[[EU4 To V2|EU4ToVic2]]  
[[Home]]
