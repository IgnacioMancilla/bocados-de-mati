<script>
  /**
   * Props:
   *  topColor   – main fill color of the dome
   *  topColor2  – second color for gradient
   *  toppings   – array of { cx, cy, r, fill } circles drawn on top
   *  swirl      – boolean: draw marble swirl
   */
  let { topColor = '#c47f3a', topColor2, toppings = [], swirl = false, chips = false } = $props();

  const gradId = `g${Math.random().toString(36).slice(2,7)}`;
  const resolvedTop2 = $derived(topColor2 ?? topColor);
</script>

<svg viewBox="0 0 100 95" xmlns="http://www.w3.org/2000/svg" class="w-full h-full">
  <defs>
    <radialGradient id={gradId} cx="40%" cy="30%" r="65%">
      <stop offset="0%" stop-color={resolvedTop2} />
      <stop offset="100%" stop-color={topColor} />
    </radialGradient>
  </defs>

  <!-- ── Paper liner (pirotín) ── -->
  <!-- Folds -->
  <path d="M22 60 Q28 95 50 95 Q72 95 78 60 Z" fill="#f0e0c0" />
  <!-- Vertical stripes on liner -->
  {#each [30,37,44,51,58,65,72] as x}
    <line x1={x} y1="62" x2={x - 2} y2="93" stroke="#d4b896" stroke-width="0.8" stroke-linecap="round"/>
  {/each}
  <!-- Liner top edge -->
  <ellipse cx="50" cy="61" rx="28" ry="5" fill="#e8ccaa" />

  <!-- ── Muffin dome ── -->
  <ellipse cx="50" cy="42" rx="32" ry="26" fill="url(#{gradId})" />

  <!-- Marble swirl -->
  {#if swirl}
    <path d="M32 38 Q42 28 52 38 Q62 48 72 38" stroke="rgba(255,255,255,0.45)" stroke-width="3.5" fill="none" stroke-linecap="round"/>
    <path d="M36 48 Q46 38 56 48 Q66 58 76 48" stroke="rgba(0,0,0,0.12)" stroke-width="2.5" fill="none" stroke-linecap="round"/>
  {/if}

  <!-- Mini chips scattered -->
  {#if chips}
    {#each [
      {cx:38,cy:35,r:2.5},{cx:52,cy:28,r:2},{cx:62,cy:38,r:2.5},
      {cx:44,cy:48,r:2},{cx:60,cy:50,r:2.2},{cx:35,cy:50,r:1.8}
    ] as c}
      <ellipse cx={c.cx} cy={c.cy} rx={c.r} ry={c.r * 0.6} fill="#5c2d0e" transform={`rotate(-25 ${c.cx} ${c.cy})`} />
    {/each}
  {/if}

  <!-- Custom toppings (berries, etc.) -->
  {#each toppings as t}
    <circle cx={t.cx} cy={t.cy} r={t.r} fill={t.fill} />
    {#if t.shine}
      <circle cx={t.cx - t.r * 0.3} cy={t.cy - t.r * 0.3} r={t.r * 0.3} fill="rgba(255,255,255,0.5)" />
    {/if}
  {/each}

  <!-- Dome highlight -->
  <ellipse cx="40" cy="30" rx="12" ry="7" fill="rgba(255,255,255,0.18)" />
</svg>
