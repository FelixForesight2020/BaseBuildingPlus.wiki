<li>Copy the @BaseBuildingPlus folder from !Workshop to your DayZServer root folder.</li>
<li>Copy BBP.bikey file from the keys folder to your keys folder.</li>
<li>Add "-mod=@BaseBuildingPlus" to your server startup parameters.</li>
<li>Merge types.xml (located in mpmissions\dayzOffline.chernarusplus\db) with the file provided.</li>
<li>Merge or replace init.c (located in mpmissions\dayzOffline.chernarusplus) with the file provided for ONE RESTART ONLY.
IMPORTANT: Remove the init.c code or restore your original file before the next server restart or you will get duplicate cement mixers!</li>
<li>Add a folder called "BBP" to the server profile</li>
<li>inside ServerProfile/BBP add a file called "PlayerStatsDatabase.txt"</li>
<li>inside ServerProfile/BBP add a file called "config.txt". If the config.txt is missing the mod creates one automaticly on the first restart with default values.</li>
<li>put all the default values into the "config.txt" and then you can edit them - <a href="https://github.com/FelixForesight2020/BaseBuildingPlus/wiki/Config">Instructions</a>
</li>