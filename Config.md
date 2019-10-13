  <div id="wiki-content" class="d-flex flex-column flex-md-row">
    <div id="wiki-body" class="mt-4 flex-auto min-width-0 gollum-markdown-content instapaper_body">
        <div class="markdown-body">
          <h2>
<a id="user-content-config" class="anchor" href="#config" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Config</h2>
<p>Inside the config the server owner can enable/disable and modify gameplay mechanics provided by BaseBuildingPlus. The config needs to be placed inside the "ServerProfile/BBP/config.txt". All the values that are listed inside the "Default Config Content" need to be inside the config but the values can be edited. If the config.txt is missing the mod creates one automaticly on the first restart with default values.</p>
<h3>
<a id="user-content-example-default-config" class="anchor" href="#example-default-config" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a><a href="https://github.com/mrw00kie/BaseBuildingPlusWiki/blob/master/config.txt">Example default config</a>
</h3>
<h3>
<a id="user-content-default-config-content" class="anchor" href="#default-config-content" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Default Config Content:</h3>
<table>
<thead>
<tr>
<th>Variable Name</th>
<th>Default Value</th>
<th>Value Range</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>humanity</td>
<td>1</td>
<td>0 - 1</td>
<td>0 = humanity system off, 1 = humanity system on</td>
</tr>
<tr>
<td>humanityIconShowValue</td>
<td>1</td>
<td>0 - 1</td>
<td>0 = hide humanity value 1 = show humanity value</td>
</tr>
<tr>
<td>humanityKillHeroBandit</td>
<td>250</td>
<td>-100000 - +100000</td>
<td>humanity an hero gets for killing a bandit</td>
</tr>
<tr>
<td>humanityKillBanditBandit</td>
<td>-150</td>
<td>-100000 - +100000</td>
<td>humanity a bandit gets for killing a bandit</td>
</tr>
<tr>
<td>humanityKillHeroHero</td>
<td>-300</td>
<td>-100000 - +100000</td>
<td>humanity an hero gets for killing an hero</td>
</tr>
<tr>
<td>humanityKillBanditHero</td>
<td>-250</td>
<td>-100000 - +100000</td>
<td>humanity a bandit gets for killing an hero</td>
</tr>
<tr>
<td>humanityKillHeroBambi</td>
<td>-150</td>
<td>-100000 - +100000</td>
<td>humanity an hero gets for killing a bambi</td>
</tr>
<tr>
<td>humanityKillBanditBambi</td>
<td>-100</td>
<td>-100000 - +100000</td>
<td>humanity a bandit gets for killing a bambi</td>
</tr>
<tr>
<td>humanityKillBambiBambi</td>
<td>-150</td>
<td>-100000 - +100000</td>
<td>humanity a bambi gets for killing a bambi</td>
</tr>
<tr>
<td>humanityKillBambiHero</td>
<td>-300</td>
<td>-100000 - +100000</td>
<td>humanity a bambi gets for killing an hero</td>
</tr>
<tr>
<td>humanityKillBambiBandit</td>
<td>250</td>
<td>-100000 - +100000</td>
<td>humanity a bambi gets for killing a bandit</td>
</tr>
<tr>
<td>humanityKillZombie</td>
<td>25</td>
<td>-100000 - +100000</td>
<td>humanity a player gets for killing a zombie</td>
</tr>
<tr>
<td>humanityDefault</td>
<td>1000</td>
<td>-100000 - +100000</td>
<td>default starting humanity</td>
</tr>
<tr>
<td>humanityHero1</td>
<td>2000</td>
<td>-100000 - +100000</td>
<td>humanity needed to become a hero level 1</td>
</tr>
<tr>
<td>humanityHero2</td>
<td>6000</td>
<td>-100000 - +100000</td>
<td>humanity needed to become a hero level 2</td>
</tr>
<tr>
<td>humanityHero3</td>
<td>12000</td>
<td>-100000 - +100000</td>
<td>humanity needed to become a hero level 3</td>
</tr>
<tr>
<td>humanityBandit1</td>
<td>0</td>
<td>-100000 - +100000</td>
<td>humanity needed to become a bandit level 1</td>
</tr>
<tr>
<td>humanityBandit2</td>
<td>-4000</td>
<td>-100000 - +100000</td>
<td>humanity needed to become a bandit level 2</td>
</tr>
<tr>
<td>humanityBandit3</td>
<td>-10000</td>
<td>-100000 - +100000</td>
<td>humanity needed to become a bandit level 3</td>
</tr>
<tr>
<td>BaseDestruction</td>
<td>1</td>
<td>0 - 1</td>
<td>0 = basedestructio off, 1 = basedestructio on</td>
</tr>
<tr>
<td>BaseDestructionTime</td>
<td>50</td>
<td>-100000 - +100000</td>
<td>time to dismantle a structure from the inside</td>
</tr>
<tr>
<td>BaseDestructionTimeTier1</td>
<td>100</td>
<td>-100000 - +100000</td>
<td>time to destroy a structure from the outside</td>
</tr>
<tr>
<td>BaseDestructionTimeTier2</td>
<td>200</td>
<td>-100000 - +100000</td>
<td>time to destroy a structure from the outside</td>
</tr>
<tr>
<td>BaseDestructionTimeTier3</td>
<td>300</td>
<td>-100000 - +100000</td>
<td>time to destroy a structure from the outside</td>
</tr>
</tbody>
</table>

