See [Full-List](https://github.com/RandomGgames/Statistics-Data-Pack/wiki/Full-List) for all values.

Scoreboard objectives are named in such a way that the ID is shortened to 15 characters and depending on the type of statistic, a letter is put in front. If the value is TRUE, it will be generated. Otherwise, it will not be generated. An example of each objective for acacia_boat below

|ID|ObjectiveName|Type|Prefix|
|-|-|-|-|
|example_id|ExampleId|Single||
|example_id|ExampleId|Custom||
|example_id|mExampleId|Mined|m|
|example_id|bExampleId|Broken|b|
|example_id|cExampleId|Crafted|c|
|example_id|uExampleId|Used|u|
|example_id|pExampleId|Picked Up|p|
|example_id|dExampleId|Dropped|d|
|example_id|kExampleId|Killed|k|
|example_id|xExampleId|Killed By|x|


So for example, the id `stone` has the abbreviated name Stn and has a `mined` statistic, so the objective name for the `minecraft.mined:minecraft.stone` statistic is `mStn`. To show this on the sidebar, the command is `/scoreboard objectives setdisplay sidebar mStn`