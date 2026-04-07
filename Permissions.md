<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Permissions</h1>
<hr>
<h2>Permission Nodes</h2>

Permission | Description | Default
-- | -- | --
vexora.veinminer.use | Allows using veinminer | All players
vexora.veinminer.toggle | Allows toggling on/off with /vm toggle | All players
vexora.veinminer.stats | Allows viewing stats with /vm stats | All players
vexora.veinminer.admin | Allows /vm reload and admin commands | OP
vexora.veinminer.bypass.limit | Bypass the max block limit (unlimited) | OP
vexora.veinminer.bypass.cooldown | Bypass the cooldown timer | OP
vexora.veinminer.bypass.world | Bypass world whitelist/blacklist | OP
vexora.veinminer.limit.<number> | Set a specific max block limit | Not set
vexora.veinminer.update.notify | Receive update notifications on join | OP


<hr>
<h2>Permission-Based Limits</h2>
<p>The <code>vexora.veinminer.limit.&lt;number&gt;</code> permission lets you assign different block limits to different ranks. The plugin finds the <strong>highest</strong> granted limit for the player.</p>
<h3>How it works</h3>
<ol>
<li>Player has <code>vexora.veinminer.limit.64</code> → can mine veins up to 64 blocks</li>
<li>Config has <code>per-block-limits.DIAMOND_ORE: 16</code> → diamond veins capped at 16</li>
<li>Result: player mines max <strong>16 diamond</strong> blocks (config caps it) but <strong>64 coal</strong> blocks (no per-block limit set, or per-block limit is higher)</li>
</ol>
<p><strong>Priority order:</strong></p>
<pre><code>bypass permission (unlimited)
  → permission-based limit
    → per-block config limit
      → global max-blocks
</code></pre>
<p>The <strong>lower</strong> of the permission limit and config limit is used.</p>
<hr>
<h2>LuckPerms Setup</h2>
<h3>Basic setup</h3>
<pre><code class="language-bash"># All players can use veinminer (already default)
/lp group default permission set vexora.veinminer.use true

# Default rank: 32 blocks max
/lp group default permission set vexora.veinminer.limit.32 true

# VIP rank: 64 blocks max
/lp group vip permission set vexora.veinminer.limit.64 true

# MVP rank: 128 blocks max
/lp group mvp permission set vexora.veinminer.limit.128 true

# Admin rank: unlimited + no cooldown
/lp group admin permission set vexora.veinminer.bypass.limit true
/lp group admin permission set vexora.veinminer.bypass.cooldown true
/lp group admin permission set vexora.veinminer.admin true
</code></pre>
<h3>Disabling veinminer for a rank</h3>
<pre><code class="language-bash"># Guests cannot use veinminer
/lp group guest permission set vexora.veinminer.use false
</code></pre>
<h3>Per-player override</h3>
<pre><code class="language-bash"># Give a specific player a higher limit
/lp user PlayerName permission set vexora.veinminer.limit.256 true
</code></pre>
<hr>
<h2>GroupManager Setup</h2>
<pre><code class="language-yaml">groups:
  default:
    permissions:
      - vexora.veinminer.use
      - vexora.veinminer.limit.32
  vip:
    permissions:
      - vexora.veinminer.limit.64
  admin:
    permissions:
      - vexora.veinminer.admin
      - vexora.veinminer.bypass.limit
      - vexora.veinminer.bypass.cooldown
</code></pre>
<hr>
<h2>PermissionsEx Setup</h2>
<pre><code class="language-yaml">groups:
  default:
    permissions:
      - vexora.veinminer.use
      - vexora.veinminer.limit.32
  vip:
    inheritance:
      - default
    permissions:
      - vexora.veinminer.limit.64
  admin:
    inheritance:
      - vip
    permissions:
      - vexora.veinminer.admin
      - vexora.veinminer.bypass.limit
      - vexora.veinminer.bypass.cooldown
</code></pre></body></html><!--EndFragment-->
</body>
</html>