<script>
  let {
    count = 18,
    glyphs = ['✦', '✧', '✶', '✺', '✹', '·'],
    durationS = [8, 18],
    sizeRange = [8, 20],
    class: className = '',
    ...rest
  } = $props();

  const items = Array.from({ length: count }, () => ({
    glyph: glyphs[Math.floor(Math.random() * glyphs.length)],
    left: Math.random() * 100,
    duration: durationS[0] + Math.random() * (durationS[1] - durationS[0]),
    delay: Math.random() * durationS[1],
    size: sizeRange[0] + Math.random() * (sizeRange[1] - sizeRange[0]),
    opacity: 0.4 + Math.random() * 0.5,
  }));
</script>

<div aria-hidden="true" class="pui-sparkle-field {className}" {...rest}>
  {#each items as it}
    <span
      class="pui-sparkle-field__item"
      style="left: {it.left}%; font-size: {it.size}px; --pui-sparkle-peak: {it.opacity.toFixed(2)}; animation-duration: {it.duration}s; animation-delay: {it.delay}s;"
    >{it.glyph}</span>
  {/each}
</div>
