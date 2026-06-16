<script>
  let {
    logos = [],
    speed = 40,
    gap = 56,
    fade = true,
    pauseOnHover = false,
    class: className = '',
    style: extraStyle = '',
    ...rest
  } = $props();

  const items = $derived([...logos, ...logos]);
</script>

<div
  class="pui-marquee {fade ? 'pui-marquee--fade' : ''} {pauseOnHover ? 'pui-marquee--paused-on-hover' : ''} {className}"
  style="--pui-marquee-speed: {speed}s; --pui-marquee-gap: {gap}px; {extraStyle}"
  {...rest}
>
  <div class="pui-marquee__track">
    {#each items as logo, i}
      <span class="pui-marquee__item">
        {#if logo.kind === 'img'}
          <img src={logo.src} alt={logo.alt ?? ''} />
        {:else}
          <span class="pui-marquee__text">{logo.label}</span>
        {/if}
      </span>
    {/each}
  </div>
</div>
