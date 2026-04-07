<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Messages &amp; Languages</h1>
<p>All plugin messages are stored in <code>plugins/VexoraVeinMiner/messages.yml</code>, separate from the main config. This makes translation easy without touching gameplay settings.</p>
<hr>
<h2>Changing Language</h2>
<p>Vexora ships with 9 pre-made language files in the <code>languages/</code> folder on GitHub:</p>

File | Language
-- | --
messages_en.yml | 🇬🇧 English (default)
messages_hu.yml | 🇭🇺 Magyar (Hungarian)
messages_de.yml | 🇩🇪 Deutsch (German)
messages_es.yml | 🇪🇸 Español (Spanish)
messages_fr.yml | 🇫🇷 Français (French)
messages_ru.yml | 🇷🇺 Русский (Russian)
messages_zh.yml | 🇨🇳 简体中文 (Chinese Simplified)
messages_pt.yml | 🇧🇷 Português (Portuguese)
messages_tr.yml | 🇹🇷 Türkçe (Turkish)


<hr>
<h2>Color Codes</h2>
<p>Vexora supports both legacy and hex color codes in all messages:</p>
<p><strong>Legacy codes:</strong></p>
<pre><code>&amp;0 Black       &amp;1 Dark Blue    &amp;2 Dark Green   &amp;3 Dark Aqua
&amp;4 Dark Red    &amp;5 Dark Purple  &amp;6 Gold         &amp;7 Gray
&amp;8 Dark Gray   &amp;9 Blue         &amp;a Green        &amp;b Aqua
&amp;c Red         &amp;d Light Purple &amp;e Yellow       &amp;f White
&amp;l Bold        &amp;o Italic       &amp;n Underline    &amp;m Strikethrough
&amp;k Magic       &amp;r Reset
</code></pre>
<p><strong>Hex colors:</strong></p>
<pre><code>&amp;#FF5555  — Red
&amp;#55FF55  — Green
&amp;#5555FF  — Blue
&amp;#FFD700  — Gold
&amp;#FF69B4  — Pink
</code></pre>
<p><strong>Example:</strong></p>
<pre><code class="language-yaml">prefix: "&amp;8[&amp;#55FF55✦ Vexora&amp;8] &amp;7"
enabled: "&amp;#55FF55VeinMiner &amp;#00AA00enabled&amp;#55FF55!"
</code></pre>
<hr>
<h2>Custom Translation</h2>
<p>You can edit <code>messages.yml</code> directly. Every key is optional — if a key is missing, the plugin falls back to the default English value.</p>
<p><strong>Tips:</strong></p>
<ul>
<li>Keep the <code>%placeholder%</code> values unchanged</li>
<li>Test color codes with <code>/vm info</code> after reloading</li>
<li>Use hex colors for gradient effects</li>
<li>Don't remove the <code>prefix</code> key</li>
</ul>
<hr>
<h2>Contributing Translations</h2>
<p>Want to add a new language? Create a <code>messages_xx.yml</code> file following the English template and submit a Pull Request on <a href="https://github.com/VexoraStudios/Vexora-VeinMiner">GitHub</a>.</p></body></html><!--EndFragment-->
</body>
</html># Messages & Languages

All plugin messages are stored in `plugins/VexoraVeinMiner/messages.yml`, separate from the main config. This makes translation easy without touching gameplay settings.

---

## Changing Language

Vexora ships with 9 pre-made language files in the `languages/` folder on GitHub:

| File | Language |
|------|----------|
| `messages_en.yml` | 🇬🇧 English (default) |
| `messages_hu.yml` | 🇭🇺 Magyar (Hungarian) |
| `messages_de.yml` | 🇩🇪 Deutsch (German) |
| `messages_es.yml` | 🇪🇸 Español (Spanish) |
| `messages_fr.yml` | 🇫🇷 Français (French) |
| `messages_ru.yml` | 🇷🇺 Русский (Russian) |
| `messages_zh.yml` | 🇨🇳 简体中文 (Chinese Simplified) |
| `messages_pt.yml` | 🇧🇷 Português (Portuguese) |
| `messages_tr.yml` | 🇹🇷 Türkçe (Turkish) |

**To switch language:**

1. Download the desired language file from [[GitHub](https://github.com/VexoraStudios/Vexora-VeinMiner/tree/main/languages)](https://github.com/VexoraStudios/Vexora-VeinMiner/tree/main/languages)
2. Rename it to `messages.yml`
3. Replace the existing `messages.yml` in `plugins/VexoraVeinMiner/`
4. Run `/vm reload`

---

## Message Keys

| Key | Default (English) | Placeholders |
|-----|-------------------|--------------|
| `prefix` | `&8[&a✦ Vexora&8] &7` | — |
| `enabled` | `&aVeinMiner &2enabled&a!` | — |
| `disabled` | `&aVeinMiner &cdisabled&a.` | — |
| `reloaded` | `&aConfig reloaded successfully!` | — |
| `no-permission` | `&cYou don't have permission.` | — |
| `blacklisted` | `&cYou are blacklisted from using VeinMiner.` | — |
| `world-disabled` | `&cVeinMiner is disabled in this world.` | — |
| `region-denied` | `&cVeinMiner is not allowed in this region.` | — |
| `cooldown` | `&cVeinMiner on cooldown! &7(%remaining%s remaining)` | `%remaining%` |
| `stats` | `&7You have vein-mined &a%total_blocks% &7blocks total.` | `%total_blocks%` |
| `stats-reset` | `&aYour stats have been reset.` | — |
| `update-available` | `&aNew version available! &fv%new_version%` | `%new_version%`, `%current_version%` |

**Multi-line messages:** `info` and `help` are lists with additional placeholders:

| Placeholder | Description |
|-------------|-------------|
| `%version%` | Plugin version |
| `%status%` | ON/OFF status |
| `%max_blocks%` | Max block limit |
| `%require_sneak%` | Yes/No |
| `%cooldown%` | Cooldown value or OFF |
| `%animation%` | ON/OFF |
| `%player_blocks%` | Player's total blocks mined |

---

## Color Codes

Vexora supports both legacy and hex color codes in all messages:

**Legacy codes:**
```
&0 Black       &1 Dark Blue    &2 Dark Green   &3 Dark Aqua
&4 Dark Red    &5 Dark Purple  &6 Gold         &7 Gray
&8 Dark Gray   &9 Blue         &a Green        &b Aqua
&c Red         &d Light Purple &e Yellow       &f White
&l Bold        &o Italic       &n Underline    &m Strikethrough
&k Magic       &r Reset
```

**Hex colors:**
```
&#FF5555  — Red
&#55FF55  — Green
&#5555FF  — Blue
&#FFD700  — Gold
&#FF69B4  — Pink
```

**Example:**
```yaml
prefix: "&8[&#55FF55✦ Vexora&8] &7"
enabled: "&#55FF55VeinMiner &#00AA00enabled&#55FF55!"
```

---

## Custom Translation

You can edit `messages.yml` directly. Every key is optional — if a key is missing, the plugin falls back to the default English value.

**Tips:**
- Keep the `%placeholder%` values unchanged
- Test color codes with `/vm info` after reloading
- Use hex colors for gradient effects
- Don't remove the `prefix` key

---

## Contributing Translations

Want to add a new language? Create a `messages_xx.yml` file following the English template and submit a Pull Request on [[GitHub](https://github.com/VexoraStudios/Vexora-VeinMiner)](https://github.com/VexoraStudios/Vexora-VeinMiner).