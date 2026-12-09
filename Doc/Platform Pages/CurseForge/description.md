<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Join Discord"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary"><img src="https://img.shields.io/badge/Requires-Dasik_Library-red?style=for-the-badge&amp;logo=modrinth" alt="Requires Dasik Library"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <img src="https://img.shields.io/badge/Environment-Server_&amp;_Client-success?style=for-the-badge" alt="Server &amp; Client">
  <img src="https://img.shields.io/badge/Language-Java_17_to_25-orange?style=for-the-badge&amp;logo=java" alt="Java 17-25">
  <img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0">
  <img src="https://img.shields.io/badge/Minecraft-1.20.1_to_26.x-brightgreen?style=for-the-badge" alt="Minecraft 1.20.1 to 26.x">
  <a href="https://ko-fi.com/dasikigaijin"><img src="https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?style=for-the-badge&amp;logo=kofi&amp;logoColor=white" alt="Support on Ko-fi"></a>
</p>
<h2>🦅 Creative Fly Speed</h2>
<blockquote><p><strong>"Unchain Creative Flight. Precision Maneuvering Meets Hypersonic World Navigation."</strong></p></blockquote>
<hr>
<h2>📖 Introduction</h2>
<p>Building massive mega-structures, laying complex redstone contraptions, or surveying vast landscapes in Minecraft's Creative Mode can be frustrating with vanilla's sluggish, fixed flight speed. Double-tapping sprint gives only a small speed boost, leaving long-distance navigation slow and tedious. On the other hand, when trying to detail interiors or place blocks in tight quarters, vanilla flight can feel too fast and floaty, causing you to constantly overshoot your target.</p>
<p><strong>Creative Fly Speed</strong> gives you complete, calibrated control over your creative and spectator flight velocities. Built with lightweight server-authoritative architecture under the <strong>Vanilla Outsider Collection</strong>, it introduces permille-based speed multipliers ($1000 = 1.0\times$), independent Creative vs. Spectator GameRules, an ergonomic <code>/cfs</code> Brigadier command suite, and an optional ModMenu &amp; YACL client configuration screen.</p>
<blockquote><p><strong>1 Jar 1 Version Policy:</strong> I build <strong>1 dedicated JAR for each Minecraft version</strong> (e.g. MC 1.20.1, MC 1.21.1, MC 1.21.11, MC 26.1.2, MC 26.2, MC 26.3). Please download the exact build that matches your Minecraft installation! <strong>Multiplayer Architecture (Server-Authoritative):</strong> Install on your dedicated server and all players can fly at custom speeds! Vanilla clients can connect freely with zero required client-side mod installations. Installing on the client enables the optional in-game configuration GUI.</p></blockquote>
<p>Part of the <strong>Vanilla Outsider Collection</strong> — lightweight mods designed to refine and elevate the vanilla Minecraft experience.</p>
<hr>
<h2>✨ Features</h2>
<h3>⚡ Pure $O(1)$ Lightweight Velocity Scaling</h3>
<ul>
  <li><strong>Zero Heap Allocations:</strong> Computes velocity on player tick with pure primitive arithmetic ($0\text{ bytes}$ GC pressure).</li>
  <li><strong>Stale State Gating:</strong> Only updates player abilities when the target speed actually changes, generating zero unnecessary network packets.</li>
</ul>
<h3>🎯 Granular Permille Speed Calibration</h3>
<ul>
  <li><strong>Intuitive Permille Multipliers:</strong> Speeds are configured in permille, where <strong>$1000 = 1.0\times$</strong> default vanilla flight speed ($0.05\text{ blocks/tick}$).</li>
  <li><strong>Micro-Building Precision:</strong> Dial speed down to $200$ ($0.2\times$) or $500$ ($0.5\times$) for micro-block placement and cinematic camera passes.</li>
  <li><strong>Supersonic Traversal:</strong> Dial speed up to $2500$ ($2.5\times$), $5000$ ($5.0\times$), or higher for lightning-fast terrain exploration.</li>
</ul>
<h3>🛡️ Independent Creative &amp; Spectator Speeds</h3>
<ul>
  <li><strong>Separate GameRules:</strong> Calibrate Creative building speed and Spectator exploration speed independently without conflicting rules.</li>
  <li><strong>Survival Integrity:</strong> When switching back to Survival or Adventure mode, your player abilities immediately revert to standard vanilla values.</li>
</ul>
<h3>🎮 Ergonomic In-Game Brigadier Command Suite</h3>
<ul>
  <li><strong>Fast Commands:</strong> Use <code>/cfs</code> or <code>/creativeflyspeed</code> to inspect current flight speeds, change values live, or reset to vanilla defaults.</li>
  <li><strong>Permission Safe:</strong> Read-only commands (<code>/cfs status</code>, <code>/cfs help</code>, <code>/cfs get</code>) are available to all players; mutation commands require Game Master permissions (Operator level 2).</li>
</ul>
<h3>🖥️ Optional Client Configuration Screen</h3>
<ul>
  <li><strong>Seamless GUI:</strong> When <strong>ModMenu</strong> and <strong>YetAnotherConfigLib (YACL)</strong> are installed on the client, access a clean visual slider settings menu directly from the Pause menu or ModMenu.</li>
  <li><strong>Dual-Context Sync:</strong> In singleplayer, slider adjustments immediately update live GameRules in real time and persist to <code>config/vo_creative_fly_speed.json</code>.</li>
</ul>
<h3>🌐 Clean World Save Resilience</h3>
<ul>
  <li><strong>Zero World Clutter:</strong> The mod stores no custom NBT entities or broken chunk data. Removing the mod at any time leaves world saves completely uncorrupted.</li>
</ul>
<hr>
<h2>📊 Feature Comparison Matrix</h2>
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
      <td><strong>Speed Calibration</strong></td>
      <td>Fixed single speed ($0.05\text{ blocks/tick}$)</td>
      <td><strong>Granular permille scaling ($1000 = 1.0\times$)</strong></td>
    </tr>
    <tr>
      <td><strong>Micro-Placement Mode</strong></td>
      <td>❌ None (constant overshooting)</td>
      <td><strong>✅ Yes (e.g. $200 = 0.2\times$ micro speed)</strong></td>
    </tr>
    <tr>
      <td><strong>Spectator Separation</strong></td>
      <td>❌ Shared or fixed</td>
      <td><strong>✅ Independent Spectator GameRule</strong></td>
    </tr>
    <tr>
      <td><strong>In-Game Commands</strong></td>
      <td>❌ Vanilla <code>/gamerule</code> only</td>
      <td><strong>✅ Dedicated <code>/cfs</code> Brigadier suite</strong></td>
    </tr>
    <tr>
      <td><strong>Optional Visual GUI</strong></td>
      <td>❌ None</td>
      <td><strong>✅ ModMenu + YACL slider screen</strong></td>
    </tr>
    <tr>
      <td><strong>Server Requirements</strong></td>
      <td>N/A</td>
      <td><strong>✅ Pure server-side; vanilla clients can join</strong></td>
    </tr>
    <tr>
      <td><strong>World Save Impact</strong></td>
      <td>Standard</td>
      <td><strong>✅ Zero persistent NBT; 100% safe uninstall</strong></td>
    </tr>
  </tbody>
</table>
<hr>
<h2>🎮 In-Game Commands Reference</h2>
<p>Use <code>/cfs</code> or <code>/creativeflyspeed</code>:</p>
<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Permissions</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>/cfs help</code></td>
      <td>All</td>
      <td>Displays the in-game command help guide</td>
    </tr>
    <tr>
      <td><code>/cfs status</code></td>
      <td>All</td>
      <td>Displays current Creative and Spectator flying speeds</td>
    </tr>
    <tr>
      <td><code>/cfs get creative</code></td>
      <td>All</td>
      <td>Prints the current Creative flight multiplier</td>
    </tr>
    <tr>
      <td><code>/cfs get spectator</code></td>
      <td>All</td>
      <td>Prints the current Spectator flight multiplier</td>
    </tr>
    <tr>
      <td><code>/cfs set creative <permille></code></td>
      <td>Operator</td>
      <td>Sets Creative flight speed ($1000 = 1.0\times$, range: $1$ to $100000$)</td>
    </tr>
    <tr>
      <td><code>/cfs set spectator <permille></code></td>
      <td>Operator</td>
      <td>Sets Spectator flight speed ($1000 = 1.0\times$, range: $1$ to $100000$)</td>
    </tr>
    <tr>
      <td><code>/cfs reset</code></td>
      <td>Operator</td>
      <td>Resets both Creative and Spectator speeds to default ($1000$)</td>
    </tr>
  </tbody>
</table>
<h3>Example Usages</h3>
<pre><code># Set Creative fly speed to 2.5x
/cfs set creative 2500

# Set Spectator fly speed to 5.0x for rapid surveying
/cfs set spectator 5000

# Reset all flight speeds to vanilla defaults
/cfs reset</code></pre>
<hr>
<h2>⚙️ Dynamic GameRules</h2>
<p>Server administrators can also configure flight speeds directly through vanilla GameRules:</p>
<table>
  <thead>
    <tr>
      <th>GameRule Key</th>
      <th>Default</th>
      <th>Value Meaning</th>
      <th>Permitted Range</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>vo_creative_fly_speed:creative_fly_speed</code></td>
      <td><code>1000</code></td>
      <td>$1000 = 1.0\times$ speed ($0.05\text{ blocks/tick}$)</td>
      <td><code>1</code> – <code>100000</code></td>
    </tr>
    <tr>
      <td><code>vo_creative_fly_speed:spectator_fly_speed</code></td>
      <td><code>1000</code></td>
      <td>$1000 = 1.0\times$ speed ($0.05\text{ blocks/tick}$)</td>
      <td><code>1</code> – <code>100000</code></td>
    </tr>
  </tbody>
</table>
<hr>
<h2>📦 Multi-Era Version Support</h2>
<p>I actively maintain Creative Fly Speed across 6 master version anchors under the <strong>1 Jar 1 Version Policy</strong>:</p>
<ul>
  <li><strong>Modern Sovereign Anchors:</strong> <code>MC 26.3</code>, <code>MC 26.2</code>, <code>MC 26.1.2</code> (Requires Fabric API + Dasik Library <code>v1.9.0+</code>)</li>
  <li><strong>Transitional Anchors:</strong> <code>MC 1.21.11</code>, <code>MC 1.21.1</code> (Requires Fabric API + Dasik Library)</li>
  <li><strong>Legacy Immortal Anchor:</strong> <code>MC 1.20.1</code> (Requires Fabric API + Dasik Library <code>v1.4.0+</code>)</li>
</ul>
<hr>
<h2>📚 Official Documentation &amp; Wiki</h2>
<ul>
  <li>🌐 <strong><a href="https://dasik-mc-studio.pages.dev/vanilla-outsider-creative-fly-speed/">Official Web Portal</a></strong> — Browse interactive documentation, formulas, and version selectors.</li>
  <li>📖 <strong><a href="https://dasik-mc-studio.pages.dev/vanilla-outsider-creative-fly-speed/">Official Documentation Portal</a></strong> — Comprehensive encyclopedic reference available in <strong>11 languages</strong> (English, German, Spanish, French, Indonesian, Japanese, Korean, Portuguese, Russian, Simplified &amp; Traditional Chinese).</li>
</ul>
<hr>
<h2>☕ Support &amp; Community</h2>
<p>If you enjoy my work and want to support ongoing multi-version maintenance and development:</p>
<ul>
  <li>☕ <strong><a href="https://ko-fi.com/dasikigaijin">Support on Ko-fi</a></strong> — Direct indie developer support</li>
  <li>💬 <strong><a href="https://discord.gg/EV99bgAFqb">Join My Discord</a></strong> — Get updates, suggest features, and report feedback</li>
</ul>