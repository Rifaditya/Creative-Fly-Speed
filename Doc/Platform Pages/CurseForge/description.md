<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Join Discord"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Server_&amp;_Client-success?style=for-the-badge" alt="Server &amp; Client">
  <img src="https://img.shields.io/badge/Language-Java_17_to_25-orange?style=for-the-badge&amp;logo=java" alt="Java 17 to 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-1.20.1_to_26.3-brightgreen?style=for-the-badge" alt="Minecraft 1.20.1 to 26.3">
</p>
<h2>Creative Fly Speed</h2>
<blockquote><p><strong>"Server-authoritative permille controls for Creative and Spectator flight speeds."</strong></p></blockquote>
<p>Vanilla Creative flight speed is fixed (<code>0.05 blocks/tick</code>), which can feel slow across large terrain surveys yet floaty when detailing tight interiors.</p>
<p><strong>Creative Fly Speed</strong> provides independent <strong>Creative</strong> and <strong>Spectator</strong> speed multipliers expressed in permille (<code>1000 = 1.0x</code>), configurable via <code>/cfs</code> commands, GameRules, or an optional ModMenu + YACL client screen.</p>
<p>Part of the <strong>Vanilla Outsider Collection</strong> — mods designed to refine vanilla gameplay mechanics.</p>
<blockquote><p><strong>1 Jar 1 Version Policy &amp; Architecture:</strong> - <strong>1 Jar 1 Version Policy:</strong> I build <strong>1 dedicated JAR for each Minecraft version</strong> (<code>1.20.1</code>, <code>1.21.1</code>, <code>1.21.11</code>, <code>26.1.2</code>, <code>26.2</code>, <code>26.3</code>). Download the build matching your Minecraft installation. - <strong>Required Dependencies:</strong> Requires <strong><a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api">Fabric API</a></strong> and <strong><a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary">Dasik Library</a></strong> (<code>&gt;=1.4.0</code> on <code>1.20.1</code>–<code>1.21.11</code>, <code>&gt;=1.9.0</code> on <code>26.1.2</code>–<code>26.3</code>). - <strong>Server-Authoritative:</strong> Install on your server and vanilla clients can fly at calibrated speeds without any client mod required.</p></blockquote>
<hr>
<h2>Features</h2>
<h3>Granular Permille Speed Calibration</h3>
<ul>
  <li><strong>Permille Scale (<code>1000 = 1.0x</code>):</strong> Scales vanilla flight (<code>0.05 blocks/tick</code>) linearly using primitive arithmetic, where <code>200</code> gives <code>0.2x</code> fine-building speed and <code>2500</code> gives <code>2.5x</code> rapid travel.</li>
  <li><strong>Dirty-Check Ability Sync:</strong> Only dispatches <code>onUpdateAbilities()</code> when the computed speed differs from the player's current speed (<code>&gt; 1e-6f</code>).</li>
</ul>
<h3>Independent Creative, Spectator &amp; Survival Isolation</h3>
<ul>
  <li><strong>Separate GameRules:</strong> Tunes Creative building and Spectator camera movement independently without mixing speeds.</li>
  <li><strong>Survival Reset:</strong> Automatically resets flight speed back to vanilla <code>0.05f</code> when switching into Survival or Adventure mode.</li>
</ul>
<h3>Brigadier Command Suite &amp; Optional YACL GUI</h3>
<ul>
  <li><strong>Commands:</strong> <code>/cfs</code> (<code>/creativeflyspeed</code>) provides read-only inspection (<code>help</code>, <code>status</code>, <code>get</code>) for all players and OP Level <code>2</code> controls (<code>set</code>, <code>reset</code>).</li>
  <li><strong>Optional Client GUI (<code>1.21.1</code>–<code>26.3</code>):</strong> When <strong><a href="https://www.curseforge.com/minecraft/mc-mods/modmenu">ModMenu</a></strong> and <strong><a href="https://www.curseforge.com/minecraft/mc-mods/yacl">YetAnotherConfigLib (YACL v3)</a></strong> are installed, exposes <code>100–20000</code> permille sliders (<code>step 100</code>) synced to live singleplayer GameRules and written to <code>config/creative_fly_speed.json</code>. <em>(Note: <code>1.20.1</code> is published at <code>1.1.0+1.20.1</code> prior to GUI integration; in worlds with active rules, live <code>/gamerule</code> / <code>/cfs</code> commands remain authoritative.)</em></li>
</ul>
<hr>
<h2>Feature Comparison Matrix</h2>
<table>
  <thead>
    <tr>
      <th>Capability</th>
      <th>Vanilla Minecraft</th>
      <th>Creative Fly Speed</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Flight Calibration</strong></td>
      <td>Fixed <code>0.05 blocks/tick</code></td>
      <td>Permille multiplier (<code>1000 = 1.0x</code>)</td>
    </tr>
    <tr>
      <td><strong>Micro-Building Slowdown</strong></td>
      <td>Not supported</td>
      <td>Supported (e.g. <code>200 = 0.2x</code>)</td>
    </tr>
    <tr>
      <td><strong>Spectator Independence</strong></td>
      <td>Shared speed</td>
      <td>Separate <code>spectator_fly_speed</code> GameRule</td>
    </tr>
    <tr>
      <td><strong>In-Game Commands</strong></td>
      <td><code>/gamerule</code> only</td>
      <td>Dedicated <code>/cfs</code> (<code>1–100000</code>)</td>
    </tr>
    <tr>
      <td><strong>Client Config GUI</strong></td>
      <td>None</td>
      <td>Optional ModMenu + YACL sliders (<code>100–20000</code> on <code>1.21.1+</code>)</td>
    </tr>
    <tr>
      <td><strong>Server Compatibility</strong></td>
      <td>Standard</td>
      <td>Server-authoritative; vanilla clients can join</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>In-Game Commands (<code>/cfs</code>, <code>/creativeflyspeed</code>)</h2>
<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Permission</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>/cfs help</code></td>
      <td>All Players</td>
      <td>Displays available commands and syntax.</td>
    </tr>
    <tr>
      <td><code>/cfs status</code></td>
      <td>All Players</td>
      <td>Displays active Creative and Spectator speeds.</td>
    </tr>
    <tr>
      <td><code>/cfs get creative</code></td>
      <td>All Players</td>
      <td>Shows the Creative flight permille multiplier.</td>
    </tr>
    <tr>
      <td><code>/cfs get spectator</code></td>
      <td>All Players</td>
      <td>Shows the Spectator flight permille multiplier.</td>
    </tr>
    <tr>
      <td><code>/cfs set creative &lt;permille&gt;</code></td>
      <td>OP (Level 2)</td>
      <td>Sets Creative speed (<code>1</code> to <code>100000</code>; <code>1000 = 1.0x</code>).</td>
    </tr>
    <tr>
      <td><code>/cfs set spectator &lt;permille&gt;</code></td>
      <td>OP (Level 2)</td>
      <td>Sets Spectator speed (<code>1</code> to <code>100000</code>; <code>1000 = 1.0x</code>).</td>
    </tr>
    <tr>
      <td><code>/cfs reset</code></td>
      <td>OP (Level 2)</td>
      <td>Resets both speeds back to <code>1000</code>.</td>
    </tr>
  </tbody>
</table>
<p>Example commands:</p>
<pre><code>/cfs set creative 2500
/cfs set spectator 5000
/cfs reset</code></pre>
<hr>
<h2>Native GameRules (<code>1–100000</code>)</h2>
<blockquote><p><strong>Config vs. In-Game GameRules:</strong> Creative Fly Speed reads speed settings live from per-world GameRules (<code>Edit Game Rules</code>, <code>/gamerule</code>, or <code>/cfs set</code>). In singleplayer, adjusting YACL sliders syncs live GameRules and writes <code>config/creative_fly_speed.json</code>.</p></blockquote>
<table>
  <thead>
    <tr>
      <th>GameRule Key</th>
      <th>Default</th>
      <th>Meaning</th>
      <th>Permitted Range</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>vo_creative_fly_speed:creative_fly_speed</code></td>
      <td><code>1000</code></td>
      <td><code>1000 = 1.0x</code> (<code>0.05 blocks/tick</code>)</td>
      <td><code>1 – 100000</code></td>
    </tr>
    <tr>
      <td><code>vo_creative_fly_speed:spectator_fly_speed</code></td>
      <td><code>1000</code></td>
      <td><code>1000 = 1.0x</code> (<code>0.05 blocks/tick</code>)</td>
      <td><code>1 – 100000</code></td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Support &amp; Credits</h2>
<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>
<blockquote><p><strong>Indonesian Users:</strong> SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.</p></blockquote>
<table>
  <thead>
    <tr>
      <th>Role</th>
      <th>Author / Link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Creator / Author</strong></td>
      <td><strong>Dasik</strong> (Rifaditya)</td>
    </tr>
    <tr>
      <td><strong>Community</strong></td>
      <td><a href="https://discord.gg/EV99bgAFqb">Official Discord</a></td>
    </tr>
    <tr>
      <td><strong>Collection</strong></td>
      <td>Vanilla Outsider Collection</td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td><a href="https://rifaditya.github.io/DSRL/license.html">Dasik Source-on-Request License (DSRL v1.0)</a></td>
    </tr>
    <tr>
      <td><strong>Documentation</strong></td>
      <td><a href="https://dasik-mc-studio.pages.dev/vanilla-outsider-creative-fly-speed/">Official Studio Docs</a></td>
    </tr>
  </tbody>
</table>
<blockquote><p><strong>Modpack Permissions &amp; Distribution:</strong><br> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (<strong>Modrinth</strong> or <strong>CurseForge</strong>). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited. <br><br> <strong>License &amp; Fork Guidelines (DSRL v1.0):</strong><br> This project is licensed under <a href="https://rifaditya.github.io/DSRL/license.html"><strong>DSRL v1.0</strong></a>. Substantial forks or community ports must credit Dasik (Rifaditya), remain under <strong>DSRL v1.0</strong>, and use a distinct name, ID, and icon.<br> <strong>Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.</strong></p></blockquote>
<hr>
<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Vanilla Outsider Collection</em><br><em>Last updated: December 9, 2026</em><br><em>Description last updated: December 9, 2026</em></p>