<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Protection Plugins</h1>
<p>Vexora VeinMiner is designed to work with <strong>any</strong> protection plugin out of the box.</p>
<hr>
<h2>How It Works</h2>
<p>Before mining each block in a vein, Vexora fires a simulated <code>BlockBreakEvent</code>. If any plugin cancels that event (because the block is in a protected region, claim, or town), Vexora skips that block.</p>
<p>This means you don't need to configure anything — if a protection plugin protects a block from normal breaking, it's also protected from vein mining.</p>
<hr>
<h2>Tested Plugins</h2>

Plugin | Status | Notes
-- | -- | --
WorldGuard | ✅ Works | Built-in hook + BlockBreakEvent check
GriefPrevention | ✅ Works | Via BlockBreakEvent
Towny | ✅ Works | Via BlockBreakEvent
Lands | ✅ Works | Via BlockBreakEvent
Residence | ✅ Works | Via BlockBreakEvent
PlotSquared | ✅ Works | Via BlockBreakEvent
BentoBox / BSkyBlock | ✅ Works | Via BlockBreakEvent
SuperiorSkyblock2 | ✅ Works | Via BlockBreakEvent
RedProtect | ✅ Works | Via BlockBreakEvent


<blockquote>
<p><strong>Any plugin</strong> that cancels <code>BlockBreakEvent</code> to protect blocks will automatically work.</p>
</blockquote>
<hr>
<h2>Config Option</h2>
<p>The protection check can be toggled in <code>config.yml</code>:</p>
<pre><code class="language-yaml">protection-check: true
</code></pre>
<ul>
<li><code>true</code> (default): Fires BlockBreakEvent for every block — full protection compatibility</li>
<li><code>false</code>: Skips the check — slightly better performance but no protection plugin support</li>
</ul>
<blockquote>
<p><strong>Warning:</strong> Only set to <code>false</code> if you have no protection plugins or if you use WorldGuard exclusively (which has its own built-in hook).</p>
</blockquote>
<hr>
<h2>Performance Note</h2>
<p>The protection check adds a small overhead because it fires an event per block. On most servers this is negligible. If you experience lag with very large veins (128+ blocks), consider:</p>
<ol>
<li>Lowering <code>max-blocks</code> in config</li>
<li>Setting per-block limits for common ores</li>
<li>Using <code>protection-check: false</code> if you only use WorldGuard</li>
</ol>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Vein mining works through claims/regions:</strong></p>
<ul>
<li>Make sure <code>protection-check: true</code> in config.yml</li>
<li>Run <code>/vm reload</code> after changing the setting</li>
<li>Test with a non-OP player (OP might bypass protection)</li>
</ul>
<p><strong>Blocks at claim borders:</strong></p>
<ul>
<li>Vexora checks each block individually, so blocks inside the claim are mined and blocks outside are skipped. The vein will be partially mined.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>