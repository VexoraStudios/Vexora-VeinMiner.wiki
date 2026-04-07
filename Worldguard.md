<html>
<body>
<!--StartFragment--><html><head></head><body><h1>WorldGuard</h1>
<p>Vexora VeinMiner has built-in WorldGuard support with two layers of protection.</p>
<hr>
<h2>Setup</h2>
<p>No setup needed. If WorldGuard is installed and enabled, Vexora detects it automatically on startup:</p>
<pre><code>  ✓ WorldGuard integration enabled
</code></pre>
<hr>
<h2>How It Works</h2>
<p>Vexora checks WorldGuard in two ways:</p>
<ol>
<li><strong>Built-in hook</strong> — Checks the <code>BLOCK_BREAK</code> flag on the origin block before starting the vein mine</li>
<li><strong>BlockBreakEvent</strong> — Each individual block in the vein is also checked via the general protection system (if <code>protection-check: true</code>)</li>
</ol>
<p>This double check ensures full compatibility even with complex region setups.</p>
<hr>
<h2>Config</h2>
<pre><code class="language-yaml">worldguard:
  enabled: true
  check-build-flag: true
  custom-flag: false
</code></pre>

Key | Default | Description
-- | -- | --
worldguard.enabled | true | Enable WorldGuard integration
worldguard.check-build-flag | true | Check BLOCK_BREAK flag on origin block
worldguard.custom-flag | false | Reserved for future custom flag support


<hr>
<h2>Region Examples</h2>
<p><strong>Deny vein mining in a region:</strong></p>
<pre><code>/rg flag &lt;region&gt; block-break deny
</code></pre>
<p>This prevents both normal breaking and vein mining.</p>
<p><strong>Allow vein mining for members only:</strong></p>
<pre><code>/rg flag &lt;region&gt; block-break -g members allow
/rg flag &lt;region&gt; block-break -g nonmembers deny
</code></pre>
<hr>
<h2>Bypass Permission</h2>
<p>Players with <code>vexora.veinminer.bypass.world</code> can vein mine regardless of world restrictions, but WorldGuard region flags are still respected unless the player is a region member/owner.</p>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Vein mining still works in protected regions:</strong></p>
<ul>
<li>Check that <code>worldguard.enabled: true</code> and <code>worldguard.check-build-flag: true</code></li>
<li>Make sure the region has <code>block-break deny</code> flag set</li>
<li>Test with a non-OP, non-member player</li>
<li>Verify WorldGuard is loaded: check console for <code>✓ WorldGuard integration enabled</code></li>
</ul>
<p><strong>WorldGuard not detected:</strong></p>
<ul>
<li>Make sure WorldGuard is installed and enabled</li>
<li>Check that WorldGuard loads before VexoraVeinMiner (it should, since it's in <code>softdepend</code>)</li>
</ul></body></html><!--EndFragment-->
</body>
</html>