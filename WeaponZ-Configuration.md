<html>
<body>
<!--StartFragment--><h1 data-start="267" data-end="295">Weapon Configuration (YML)</h1>
<p data-start="297" data-end="404">WeaponZ uses <strong data-start="310" data-end="343">YAML-based weapon definitions</strong>.<br data-start="344" data-end="347">
Each weapon is defined in its own <code data-start="381" data-end="387">.yml</code> file located in:</p>
<pre class="overflow-visible! px-0!" data-start="406" data-end="442"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>plugins/WeaponZ/weapons/
</span></span></code></div></div></pre>
<p data-start="444" data-end="528">This system allows <strong data-start="463" data-end="496">full per-weapon customization</strong> without recompiling the plugin.</p>
<hr data-start="530" data-end="533">
<h2 data-start="535" data-end="565">Basic Weapon File Structure</h2>
<pre class="overflow-visible! px-0!" data-start="567" data-end="775"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">weapon:</span></span><span>
  </span><span><span class="hljs-attr">name:</span></span><span> </span><span><span class="hljs-string">"ak47"</span></span><span>
  </span><span><span class="hljs-attr">display-name:</span></span><span> </span><span><span class="hljs-string">"&amp;cAK-47"</span></span><span>

  </span><span><span class="hljs-attr">mainhand:</span></span><span>
    </span><span><span class="hljs-attr">type:</span></span><span> </span><span><span class="hljs-string">WARPED_FUNGUS_ON_A_STICK</span></span><span>
    </span><span><span class="hljs-attr">custom-model-data:</span></span><span> </span><span><span class="hljs-number">101</span></span><span>

  </span><span><span class="hljs-attr">offhand:</span></span><span>
    </span><span><span class="hljs-attr">type:</span></span><span> </span><span><span class="hljs-string">WARPED_FUNGUS_ON_A_STICK</span></span><span>
    </span><span><span class="hljs-attr">custom-model-data:</span></span><span> </span><span><span class="hljs-number">102</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="777" data-end="780">
<h2 data-start="782" data-end="806">Weapon Identification</h2>
<p data-start="808" data-end="871">WeaponZ identifies weapons <strong data-start="835" data-end="870">only by Custom Model Data (CMD)</strong>.</p>
<ul data-start="873" data-end="948">
<li data-start="873" data-end="883">
<p data-start="875" data-end="883">❌ No NBT</p>
</li>
<li data-start="884" data-end="904">
<p data-start="886" data-end="904">❌ No name prefixes</p>
</li>
<li data-start="905" data-end="935">
<p data-start="907" data-end="935">❌ No PersistentDataContainer</p>
</li>
<li data-start="936" data-end="948">
<p data-start="938" data-end="948">✅ CMD only</p>
</li>
</ul>
<p data-start="950" data-end="963">This ensures:</p>
<ul data-start="964" data-end="1040">
<li data-start="964" data-end="982">
<p data-start="966" data-end="982">High performance</p>
</li>
<li data-start="983" data-end="1018">
<p data-start="985" data-end="1018">Compatibility with resource packs</p>
</li>
<li data-start="1019" data-end="1040">
<p data-start="1021" data-end="1040">Clean item handling</p>
</li>
</ul>
<hr data-start="1042" data-end="1045">
<h2 data-start="1047" data-end="1069">Ammunition Settings</h2>
<pre class="overflow-visible! px-0!" data-start="1071" data-end="1195"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">weapon:</span></span><span>
  </span><span><span class="hljs-attr">ammunition:</span></span><span>
    </span><span><span class="hljs-attr">item-type:</span></span><span> </span><span><span class="hljs-string">SNOWBALL</span></span><span>
    </span><span><span class="hljs-attr">custom-model-data:</span></span><span> </span><span><span class="hljs-number">3</span></span><span>
    </span><span><span class="hljs-attr">magazine-size:</span></span><span> </span><span><span class="hljs-number">30</span></span><span>
    </span><span><span class="hljs-attr">reload-time:</span></span><span> </span><span><span class="hljs-number">1.5</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1197" data-end="1212">Explanation</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Field | Description
-- | --
item-type | Bukkit Material used as ammo
custom-model-data | CMD for ammo item
magazine-size | Bullets per magazine
reload-time | Reload duration (seconds)

</div></div>
<h3 data-start="2100" data-end="2115">right-click</h3>
<ul data-start="2117" data-end="2178">
<li data-start="2117" data-end="2145">
<p data-start="2119" data-end="2145"><code data-start="2119" data-end="2125">true</code> → Full-auto enabled</p>
</li>
<li data-start="2146" data-end="2178">
<p data-start="2148" data-end="2178"><code data-start="2148" data-end="2155">false</code> → Right click disabled</p>
</li>
</ul>
<hr data-start="2180" data-end="2183">
<h2 data-start="2185" data-end="2208">Recoil Configuration</h2>
<pre class="overflow-visible! px-0!" data-start="2210" data-end="2298"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">weapon:</span></span><span>
  </span><span><span class="hljs-attr">recoil:</span></span><span>
    </span><span><span class="hljs-attr">vertical:</span></span><span> </span><span><span class="hljs-number">0.35</span></span><span>
    </span><span><span class="hljs-attr">horizontal:</span></span><span> </span><span><span class="hljs-number">0.15</span></span><span>
    </span><span><span class="hljs-attr">smoothness:</span></span><span> </span><span><span class="hljs-number">0.8</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2300" data-end="2352">Recoil affects <strong data-start="2315" data-end="2330">camera only</strong>, not player movement.</p>
<hr data-start="2354" data-end="2357">
<h2 data-start="2359" data-end="2368">Sounds</h2>
<pre class="overflow-visible! px-0!" data-start="2370" data-end="2492"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">weapon:</span></span><span>
  </span><span><span class="hljs-attr">sounds:</span></span><span>
    </span><span><span class="hljs-attr">shoot:</span></span><span> </span><span><span class="hljs-string">"ak47.shoot"</span></span><span>
    </span><span><span class="hljs-attr">reload:</span></span><span> </span><span><span class="hljs-string">"entity.armor_stand.place"</span></span><span>
    </span><span><span class="hljs-attr">empty:</span></span><span> </span><span><span class="hljs-string">"entity.item.break"</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2494" data-end="2503">Supports:</p>
<ul data-start="2504" data-end="2550">
<li data-start="2504" data-end="2520">
<p data-start="2506" data-end="2520">Vanilla sounds</p>
</li>
<li data-start="2521" data-end="2550">
<p data-start="2523" data-end="2550">Resource pack custom sounds</p>
</li>
</ul>
<hr data-start="2552" data-end="2555">
<h2 data-start="2557" data-end="2584">Example Full Weapon File</h2>
<pre class="overflow-visible! px-0!" data-start="2586" data-end="3218"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">weapon:</span></span><span>
  </span><span><span class="hljs-attr">name:</span></span><span> </span><span><span class="hljs-string">"ak47"</span></span><span>
  </span><span><span class="hljs-attr">display-name:</span></span><span> </span><span><span class="hljs-string">"&amp;cAK-47"</span></span><span>

  </span><span><span class="hljs-attr">mainhand:</span></span><span>
    </span><span><span class="hljs-attr">type:</span></span><span> </span><span><span class="hljs-string">WARPED_FUNGUS_ON_A_STICK</span></span><span>
    </span><span><span class="hljs-attr">custom-model-data:</span></span><span> </span><span><span class="hljs-number">101</span></span><span>

  </span><span><span class="hljs-attr">offhand:</span></span><span>
    </span><span><span class="hljs-attr">type:</span></span><span> </span><span><span class="hljs-string">WARPED_FUNGUS_ON_A_STICK</span></span><span>
    </span><span><span class="hljs-attr">custom-model-data:</span></span><span> </span><span><span class="hljs-number">102</span></span><span>

  </span><span><span class="hljs-attr">ammunition:</span></span><span>
    </span><span><span class="hljs-attr">item-type:</span></span><span> </span><span><span class="hljs-string">SNOWBALL</span></span><span>
    </span><span><span class="hljs-attr">custom-model-data:</span></span><span> </span><span><span class="hljs-number">3</span></span><span>
    </span><span><span class="hljs-attr">magazine-size:</span></span><span> </span><span><span class="hljs-number">30</span></span><span>
    </span><span><span class="hljs-attr">reload-time:</span></span><span> </span><span><span class="hljs-number">1.5</span></span><span>

  </span><span><span class="hljs-attr">combat:</span></span><span>
    </span><span><span class="hljs-attr">damage:</span></span><span> </span><span><span class="hljs-number">7.5</span></span><span>
    </span><span><span class="hljs-attr">fire-rate:</span></span><span> </span><span><span class="hljs-number">0.1</span></span><span>
    </span><span><span class="hljs-attr">range:</span></span><span> </span><span><span class="hljs-number">100</span></span><span>
    </span><span><span class="hljs-attr">spread-normal:</span></span><span> </span><span><span class="hljs-number">0.25</span></span><span>
    </span><span><span class="hljs-attr">spread-scoped:</span></span><span> </span><span><span class="hljs-number">0.05</span></span><span>

  </span><span><span class="hljs-attr">shooting:</span></span><span>
    </span><span><span class="hljs-attr">type:</span></span><span> </span><span><span class="hljs-string">normal</span></span><span>
    </span><span><span class="hljs-attr">right-click:</span></span><span> </span><span><span class="hljs-literal">true</span></span><span>

  </span><span><span class="hljs-attr">recoil:</span></span><span>
    </span><span><span class="hljs-attr">vertical:</span></span><span> </span><span><span class="hljs-number">0.35</span></span><span>
    </span><span><span class="hljs-attr">horizontal:</span></span><span> </span><span><span class="hljs-number">0.15</span></span><span>

  </span><span><span class="hljs-attr">sounds:</span></span><span>
    </span><span><span class="hljs-attr">shoot:</span></span><span> </span><span><span class="hljs-string">"ak47.shoot"</span></span><span>
    </span><span><span class="hljs-attr">reload:</span></span><span> </span><span><span class="hljs-string">"entity.armor_stand.place"</span></span><span>
    </span><span><span class="hljs-attr">empty:</span></span><span> </span><span><span class="hljs-string">"entity.item.break"</span></span></span></code></div></div></pre><!--EndFragment-->
</body>
</html>